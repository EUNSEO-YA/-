# 이중주차(DOUBLE_PARK) 판정 로직 재설계 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `ai/tracking/jetson_vehicle_tracking_baseline.py`의 `DOUBLE_PARK` 판정을 "차량 대 차량 바운딩박스 겹침 + 도착 시간순 귀책"에서 "차량 대 (피해 후보가 점유한) 주차구역 폴리곤 겹침 + 시간순 무관 판정"으로 바꿔, 리뷰에서 확인된 두 가지 치명적 결함을 고친다.

**Architecture:** 기존 `_bbox_to_polygon` 기반 차량-차량 비교를 제거하고, (1) 구역 자기 면적을 분모로 쓰는 새 `zone_coverage_ratio` 함수, (2) 차량이 겹치는 구역들 중 "내 자리"로 볼 스팟형 구역을 고르는 `_home_zone_overlap` 헬퍼, (3) 상대 차량의 홈 구역을 침범했는지로 판정하는 `ViolationMonitor.update()` 로 교체한다. `classify_violation`은 `blocked_vehicle_overlap_ratio: float`이 아니라 `blocked_zone: ZoneOverlap`을 받도록 바꿔, DOUBLE_PARK 이벤트에도 실제 zone 정보가 실리게 한다.

**Tech Stack:** Python 3.12(표준 라이브러리만 사용, 외부 의존성 없음), `unittest`(파일 내장 `--self-test`로 실행).

## Global Constraints

- 이 파일은 단일 파일 베이스라인이다. 새 함수/헬퍼도 같은 파일 안에 추가한다(별도 모듈 분리 없음).
- 좌표는 항상 0~1 정규화 값이다. 새로 추가하는 함수도 기존 `BoundingBox`/`NormalizedPolygon`을 그대로 사용한다.
- 기존 공개 함수 시그니처(`overlap_ratio`, `classify_zone_overlaps` 등)는 변경하지 않는다 — 새 동작은 새 함수로 추가한다.
- 테스트는 `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.<test_name> -v`로 개별 실행하고, 전체 회귀는 `python ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`로 확인한다(둘 다 이 저장소에서 검증 완료).
- 작업 브랜치는 `feature/ai/269-double-park-zone-fix`(이미 `feature/ai/263-double-park` 위에 로컬로 생성돼 있음). 매 태스크 끝에 커밋한다.

---

### Task 1: `zone_coverage_ratio` — 구역 자기 면적을 분모로 쓰는 겹침 계산 추가

**배경**: 기존 `overlap_ratio(polygon, bbox)`는 항상 두 번째 인자(`bbox`)의 면적을 분모로 쓴다(§5.1 "차체 기준"). 이중주차 판정에서 가해 차량 자신을 분모로 쓰면, 가해 차량이 피해 차량의 스팟보다 훨씬 크기만 해도(트럭 vs 오토바이 등) 실제로는 그 스팟을 거의 다 덮었는데도 비율이 낮게 나와 임계값을 못 넘긴다(리뷰에서 실측 확인: 완전 포함 상황에서 7.1%). 구역 자체 면적을 분모로 쓰면 가해 차량 크기와 무관하게 "그 스팟이 몇 % 침범당했는지"를 일관되게 잴 수 있다.

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:195` (바로 다음 줄에 새 함수 삽입, `_bbox_to_polygon` 정의 앞)
- Test: `ai/tracking/jetson_vehicle_tracking_baseline.py:911` (바로 다음 줄에 새 테스트 삽입, `test_restricted_zone_flagged_after_min_dwell` 앞)

**Interfaces:**
- Produces: `zone_coverage_ratio(zone: ParkingZone, bbox: BoundingBox) -> float` — Task 4에서 `ViolationMonitor.update()`가 사용.

- [ ] **Step 1: 실패하는 테스트 작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 911번째 줄(`test_overlap_ratio_half_overlap` 끝, `test_restricted_zone_flagged_after_min_dwell` 시작 전) 바로 뒤에 삽입:

```python
    def test_zone_coverage_ratio_full_containment_regardless_of_bbox_size(self) -> None:
        """리뷰에서 발견된 회귀 시나리오: 작은 구역을 훨씬 큰 바운딩박스가 완전히
        덮어도(트럭이 오토바이 스팟을 덮는 경우), 구역 자기 면적 기준이므로
        100%로 나와야 한다 — 기존 overlap_ratio(차체 기준)로는 7.1%밖에 안 됐다."""
        moto_spot = self.make_zone("GEN-MOTO", ZoneType.GENERAL, [(0.10, 0.10), (0.15, 0.10), (0.15, 0.20), (0.10, 0.20)])
        truck_bbox = BoundingBox(0.06, 0.05, 0.40, 0.25)  # moto_spot을 완전히 포함
        self.assertAlmostEqual(zone_coverage_ratio(moto_spot, truck_bbox), 1.0)

    def test_zone_coverage_ratio_partial_overlap(self) -> None:
        spot = self.make_zone("GEN-A", ZoneType.GENERAL, [(0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)])
        intruding_bbox = BoundingBox(0.05, 0.0, 0.24, 0.3)  # spot 안쪽 0.15 + 바깥쪽 0.04
        self.assertAlmostEqual(zone_coverage_ratio(spot, intruding_bbox), 0.75)

    def test_zone_coverage_ratio_no_overlap(self) -> None:
        spot = self.make_zone("GEN-A", ZoneType.GENERAL, [(0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)])
        far_bbox = BoundingBox(0.50, 0.50, 0.70, 0.70)
        self.assertEqual(zone_coverage_ratio(spot, far_bbox), 0.0)
```

- [ ] **Step 2: 테스트 실패 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_coverage_ratio_full_containment_regardless_of_bbox_size -v`
Expected: FAIL — `NameError: name 'zone_coverage_ratio' is not defined`

- [ ] **Step 3: 최소 구현 작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 195번째 줄(`overlap_ratio` 함수 끝) 바로 뒤, `_bbox_to_polygon` 정의(198번째 줄) 앞에 삽입:

```python


def zone_coverage_ratio(zone: ParkingZone, bbox: BoundingBox) -> float:
    """차량 바운딩박스가 구역 폴리곤 면적의 몇 %를 덮고 있는지(구역 기준) 계산한다.

    `overlap_ratio`(차체 기준)와 반대로 분모가 구역 자신의 면적이라, 차량 크기와
    무관하게 "이 구역이 얼마나 침범당했는지"를 일관되게 잴 수 있다(이중주차 판정용).
    """

    zone_area = _polygon_area(zone.polygon.points)
    if zone_area <= 0.0:
        return 0.0
    clipped = clip_polygon_to_bbox(zone.polygon.points, bbox)
    return _polygon_area(clipped) / zone_area
```

- [ ] **Step 4: 테스트 통과 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_coverage_ratio_full_containment_regardless_of_bbox_size jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_coverage_ratio_partial_overlap jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_coverage_ratio_no_overlap -v`
Expected: 3개 다 PASS

- [ ] **Step 5: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "feat(ai): 구역 면적 기준 겹침 계산(zone_coverage_ratio) 추가 269"
```

---

### Task 2: `_home_zone_overlap` — 차량의 "홈 구역" 판별 헬퍼 추가

**배경**: 시간순 귀책을 없애는 대신, "이 차가 자기 스팟이 아닌 다른 차의 스팟을 침범했는가"로 판정하려면 먼저 각 차량의 "홈 구역"(가장 크게 겹치는 스팟형 구역)을 알아야 한다. `AISLE`/`ENTRY_EXIT`은 주차 스팟이 아니므로 홈 구역 후보에서 제외한다(AISLE_BLOCK이 이미 별도로 처리, ENTRY_EXIT은 애초에 `classify_zone_overlaps`가 걸러냄).

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:278` (`classify_zone_overlaps` 끝, `classify_violation` 시작 전에 삽입)
- Test: `ai/tracking/jetson_vehicle_tracking_baseline.py:945` (`test_aisle_block_takes_priority_over_restricted_zone` 끝, `test_double_park_priority_between_aisle_and_restricted` 시작 전에 삽입 — 정확한 삽입 지점은 Task 3에서 기존 이중주차 테스트를 교체하므로, 지금은 그 테스트가 있던 자리 바로 앞에 넣는다)

**Interfaces:**
- Consumes: `ZoneOverlap`(기존), `ZoneType`(기존)
- Produces: `_home_zone_overlap(overlaps: Sequence[ZoneOverlap]) -> ZoneOverlap | None` — Task 4에서 `ViolationMonitor.update()`가 사용.

- [ ] **Step 1: 실패하는 테스트 작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 945번째 줄(`test_aisle_block_takes_priority_over_restricted_zone` 끝) 바로 뒤에 삽입:

```python

    def test_home_zone_overlap_picks_spot_type_ignoring_aisle(self) -> None:
        aisle = self.make_zone("AISLE-01", ZoneType.AISLE, [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0)])
        spot = self.make_zone("GEN-01", ZoneType.GENERAL, [(0.0, 0.0), (0.5, 0.0), (0.5, 1.0), (0.0, 1.0)])
        bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
        overlaps = classify_zone_overlaps(bbox, [aisle, spot], min_overlap_ratio=0.40)
        home = _home_zone_overlap(overlaps)
        assert home is not None
        self.assertEqual(home.zone.zone_id, "GEN-01")

    def test_home_zone_overlap_none_when_only_aisle(self) -> None:
        aisle = self.make_zone("AISLE-01", ZoneType.AISLE, [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0)])
        bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
        overlaps = classify_zone_overlaps(bbox, [aisle], min_overlap_ratio=0.40)
        self.assertIsNone(_home_zone_overlap(overlaps))

    def test_home_zone_overlap_none_when_no_overlaps(self) -> None:
        self.assertIsNone(_home_zone_overlap([]))
```

- [ ] **Step 2: 테스트 실패 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_home_zone_overlap_picks_spot_type_ignoring_aisle -v`
Expected: FAIL — `NameError: name '_home_zone_overlap' is not defined`

- [ ] **Step 3: 최소 구현 작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 278번째 줄(`classify_zone_overlaps` 함수 끝) 바로 뒤, `classify_violation` 정의(281번째 줄) 앞에 삽입:

```python


# 이중주차 판정에서 "내 자리"로 볼 수 있는 구역 타입. 통행로(AISLE)는 주차
# 스팟이 아니므로 홈 구역 후보에서 제외한다(AISLE_BLOCK이 별도로 처리).
_SPOT_ZONE_TYPES = frozenset({ZoneType.GENERAL, ZoneType.DISABLED, ZoneType.EV_FAST, ZoneType.EV_SLOW})


def _home_zone_overlap(overlaps: Sequence[ZoneOverlap]) -> ZoneOverlap | None:
    """겹치는 구역들 중 차량의 '홈 구역'으로 볼 수 있는 스팟형 구역을 고른다.

    `overlaps`는 이미 비율 내림차순으로 정렬돼 있다고 가정한다
    (`classify_zone_overlaps`의 반환값). AISLE 같은 비-스팟 구역이 더 높은
    비율로 앞에 있어도 건너뛰고 스팟형 구역 중 가장 비율이 높은 것을 고른다.
    """

    for item in overlaps:
        if item.zone.zone_type in _SPOT_ZONE_TYPES:
            return item
    return None
```

- [ ] **Step 4: 테스트 통과 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_home_zone_overlap_picks_spot_type_ignoring_aisle jetson_vehicle_tracking_baseline.BaselineLogicTests.test_home_zone_overlap_none_when_only_aisle jetson_vehicle_tracking_baseline.BaselineLogicTests.test_home_zone_overlap_none_when_no_overlaps -v`
Expected: 3개 다 PASS

- [ ] **Step 5: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "feat(ai): 차량의 홈 구역 판별 헬퍼(_home_zone_overlap) 추가 269"
```

---

### Task 3: `classify_violation` — `blocked_vehicle_overlap_ratio: float` → `blocked_zone: ZoneOverlap` 교체

**배경**: 지금까지 DOUBLE_PARK 이벤트는 `zone=None`으로만 발행됐다(어떤 스팟이 침범당했는지 정보 없음). `blocked_zone`을 `ZoneOverlap`(구역 + 비율)으로 받으면 DOUBLE_PARK 이벤트에도 실제 `zone_id`/`zone_type`을 실을 수 있다.

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:281-321` (`classify_violation` 전체)
- Test: `ai/tracking/jetson_vehicle_tracking_baseline.py:947-977` (`test_double_park_priority_between_aisle_and_restricted` 전체 교체)

**Interfaces:**
- Consumes: `ZoneOverlap`(기존), `ParkingZone`(기존)
- Produces: `classify_violation(overlaps, *, dwell_seconds, min_dwell_seconds, blocked_zone: ZoneOverlap | None = None) -> tuple[ViolationStatus, ParkingZone | None, float]` — Task 4에서 `ViolationMonitor.update()`가 이 새 시그니처로 호출.

- [ ] **Step 1: 실패하는 테스트로 교체**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 947번째 줄부터 977번째 줄까지(`test_double_park_priority_between_aisle_and_restricted` 전체, `def test_double_park_priority_between_aisle_and_restricted(self) -> None:`로 시작해 `self.assertEqual(status, ViolationStatus.OBSERVING)`로 끝나는 블록)를 아래 내용으로 통째로 교체:

```python
    def test_double_park_priority_between_aisle_and_restricted(self) -> None:
        victim_spot = self.make_zone("GEN-01", ZoneType.GENERAL, [(0.6, 0.6), (0.9, 0.6), (0.9, 0.9), (0.6, 0.9)])
        blocked_zone = ZoneOverlap(victim_spot, 0.9)

        # 통행로 겹침이 있으면 이중주차보다 AISLE_BLOCK이 우선한다.
        aisle = self.make_zone("AISLE-01", ZoneType.AISLE, [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0)])
        overlaps = classify_zone_overlaps(BoundingBox(0.2, 0.2, 0.5, 0.5), [aisle], min_overlap_ratio=0.40)
        status, _zone, _ratio = classify_violation(
            overlaps, dwell_seconds=700.0, min_dwell_seconds=600.0, blocked_zone=blocked_zone
        )
        self.assertEqual(status, ViolationStatus.AISLE_BLOCK)

        # 전용구역 겹침만 있으면 이중주차가 그보다 우선한다(막힌 차량이 실존 피해자이므로).
        disabled = self.make_zone("DIS-01", ZoneType.DISABLED, [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0)])
        overlaps = classify_zone_overlaps(BoundingBox(0.2, 0.2, 0.5, 0.5), [disabled], min_overlap_ratio=0.40)
        status, zone, ratio = classify_violation(
            overlaps, dwell_seconds=700.0, min_dwell_seconds=600.0, blocked_zone=blocked_zone
        )
        self.assertEqual(status, ViolationStatus.DOUBLE_PARK)
        assert zone is not None
        self.assertEqual(zone.zone_id, "GEN-01")  # 이제 피해 차량이 점유한 구역이 실제로 실린다
        self.assertAlmostEqual(ratio, 0.9)

        # 구역 겹침이 전혀 없어도 다른 차량의 홈 구역을 침범했으면 이중주차로 판정한다.
        status, zone, ratio = classify_violation(
            [], dwell_seconds=700.0, min_dwell_seconds=600.0, blocked_zone=blocked_zone
        )
        self.assertEqual(status, ViolationStatus.DOUBLE_PARK)
        assert zone is not None
        self.assertEqual(zone.zone_id, "GEN-01")
        self.assertAlmostEqual(ratio, 0.9)

        # 최소 정차 시간 미달이면 겹침이 있어도 아직 OBSERVING이다.
        status, zone, _ratio = classify_violation(
            [], dwell_seconds=10.0, min_dwell_seconds=600.0, blocked_zone=blocked_zone
        )
        self.assertEqual(status, ViolationStatus.OBSERVING)
        assert zone is not None
        self.assertEqual(zone.zone_id, "GEN-01")  # OBSERVING 중에도 어떤 구역이 위험한지 확인 가능
```

- [ ] **Step 2: 테스트 실패 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_double_park_priority_between_aisle_and_restricted -v`
Expected: FAIL — `TypeError: classify_violation() got an unexpected keyword argument 'blocked_zone'`

- [ ] **Step 3: `classify_violation` 재작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 281번째 줄부터 321번째 줄까지(`classify_violation` 함수 전체)를 아래로 교체:

```python
def classify_violation(
    overlaps: Sequence[ZoneOverlap],
    *,
    dwell_seconds: float,
    min_dwell_seconds: float,
    blocked_zone: ZoneOverlap | None = None,
) -> tuple[ViolationStatus, ParkingZone | None, float]:
    """§5.1 규칙으로 겹침 구역·다른 차량 점유 구역 침범·정차 시간을 종합해 위반 상태를 판정한다.

    여러 조건이 동시에 걸리면 통행 방해(AISLE_BLOCK) > 이중주차(DOUBLE_PARK) >
    전용구역 점유(RESTRICTED_ZONE) > 선 침범(LINE_CROSS) 순으로 하나만 보고한다.
    `blocked_zone`은 이미 정차 중인 다른 차량이 점유한 주차구역(zone)을 이
    차량이 얼마나 침범했는지를 담는다 — 어떤 차량이 어느 구역의 주인인지,
    누가 침범자인지는 이 함수가 아니라 호출부(ViolationMonitor)가 구역
    점유 정보로 결정한다(시간순이 아니라 공간 정보 기준).
    """

    if not overlaps and blocked_zone is None:
        return ViolationStatus.NONE, None, 0.0

    aisle = next((item for item in overlaps if item.zone.zone_type is ZoneType.AISLE), None)
    restricted = next((item for item in overlaps if item.zone.zone_type in RESTRICTED_ZONE_TYPES), None)

    if dwell_seconds < min_dwell_seconds:
        # 정차는 감지됐지만 최소 정차 시간(FR-PARK-008, 확정치 10분)에 미달
        candidate = aisle or restricted or (overlaps[0] if overlaps else None)
        if candidate is not None:
            return ViolationStatus.OBSERVING, candidate.zone, candidate.ratio
        if blocked_zone is not None:
            return ViolationStatus.OBSERVING, blocked_zone.zone, blocked_zone.ratio
        return ViolationStatus.OBSERVING, None, 0.0
    if aisle is not None:
        return ViolationStatus.AISLE_BLOCK, aisle.zone, aisle.ratio
    if blocked_zone is not None:
        return ViolationStatus.DOUBLE_PARK, blocked_zone.zone, blocked_zone.ratio
    if restricted is not None:
        return ViolationStatus.RESTRICTED_ZONE, restricted.zone, restricted.ratio
    if len(overlaps) >= 2:
        # 일반 구역 2곳 이상에 임계값 이상 걸쳐 있음 = 선 침범
        return ViolationStatus.LINE_CROSS, overlaps[0].zone, overlaps[0].ratio
    if overlaps:
        return ViolationStatus.NONE, overlaps[0].zone, overlaps[0].ratio
    return ViolationStatus.NONE, None, 0.0
```

- [ ] **Step 4: 테스트 통과 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_double_park_priority_between_aisle_and_restricted -v`
Expected: PASS

주의: 이 시점에서 `ViolationMonitor.update()`는 아직 옛 `blocked_vehicle_overlap_ratio=` 키워드로 `classify_violation`을 호출하고 있어 전체 `--self-test`는 이 태스크만으로는 깨진 상태다(Task 4에서 고침). 지금은 위 개별 테스트만 통과하면 된다.

- [ ] **Step 5: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "feat(ai): classify_violation이 구역 기반 blocked_zone을 받도록 교체 269"
```

---

### Task 4: `ViolationMonitor.update()` — 시간순 귀책 제거, 구역 기반 판정으로 교체

**배경**: 이게 이번 작업의 핵심이다. 기존 로직은 "나보다 먼저 정차한 차량"만 피해자 후보로 보고, 그 차의 바운딩박스와 얼마나 겹치는지를 봤다(`_bbox_to_polygon` 사용). 이 때문에 (1) 크기가 다른 차량 쌍에서 판정이 비대칭이었고, (2) 먼저 온 차가 실제로 남의 자리를 침범한 경우에도 절대 가해자가 될 수 없었다. 새 로직은 시간순 비교를 완전히 없애고, "다른 차의 홈 구역을 얼마나 침범했는가"만으로 판정한다.

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:198-201` (`_bbox_to_polygon` 삭제 — 더 이상 아무도 안 씀)
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:442-456` (`ViolationMonitor` 클래스 docstring)
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:481-565` (`update()` 메서드 전체)
- Test: `ai/tracking/jetson_vehicle_tracking_baseline.py:979-1066` (기존 3개 이중주차 monitor 테스트를 4개 새 테스트로 교체)

**Interfaces:**
- Consumes: `zone_coverage_ratio`(Task 1), `_home_zone_overlap`(Task 2), `classify_violation(..., blocked_zone=...)`(Task 3)
- Produces: `ViolationMonitor.update()`는 시그니처 변경 없음(`Sequence[VehicleBox] -> list[ViolationEvent]`), 동작만 바뀜.

- [ ] **Step 1: 실패하는 테스트로 교체**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 979번째 줄부터 1066번째 줄까지(`test_monitor_double_park_flags_later_arrival_not_earlier_car`, `test_double_park_default_threshold_catches_small_realistic_overlap`, `test_double_park_custom_threshold_can_restore_old_behavior` 세 테스트 전체, `def test_monitor_double_park_flags_later_arrival_not_earlier_car(self) -> None:`로 시작해 `self.assertEqual(len(events), 0)`로 끝나는 블록)를 아래 4개 테스트로 통째로 교체:

```python
    def test_monitor_double_park_flags_whoever_intrudes_regardless_of_arrival_order(self) -> None:
        """리뷰에서 발견된 회귀: 먼저 온 차가 실제로 옆 칸(나중에 온 차의 자리)을
        침범했다면, 시간순이 아니라 누가 실제로 침범했는지로 판정해야 한다.
        옛 로직은 '나중에 온 차만 가해자'였어서, 제대로 주차한 나중 차가 억울하게
        잡히고 실제 침범자(먼저 온 차)는 절대 안 잡혔다."""
        spot_a = self.make_zone("GEN-A", ZoneType.GENERAL, [(0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)])
        spot_b = self.make_zone("GEN-B", ZoneType.GENERAL, [(0.20, 0.0), (0.40, 0.0), (0.40, 0.3), (0.20, 0.3)])
        registry = ZoneRegistry([spot_a, spot_b])
        monitor = ViolationMonitor(registry, min_overlap_ratio=0.40, min_dwell_seconds=5.0, double_park_overlap_ratio=0.15)
        base_time = datetime(2026, 7, 27, 12, 0, 0, tzinfo=timezone.utc)

        # 먼저 온 차(track 1)가 자기 칸(GEN-A)을 벗어나 GEN-B로 침범해서 나쁘게 주차
        intruder_bbox = BoundingBox(0.05, 0.0, 0.24, 0.3)
        # 나중에 온 차(track 2)는 자기 칸(GEN-B) 안에 올바르게 주차
        victim_bbox = BoundingBox(0.24, 0.0, 0.38, 0.3)

        monitor.update([VehicleBox(track_id=1, bbox=intruder_bbox, confidence=0.9, frame_id=1, captured_at=base_time)])

        events = []
        for seconds in (6, 12):
            events = monitor.update(
                [
                    VehicleBox(track_id=1, bbox=intruder_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                    VehicleBox(track_id=2, bbox=victim_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                ]
            )

        self.assertEqual(len(events), 1)
        self.assertEqual(events[0].track_id, 1)  # 먼저 왔지만 실제로 침범한 쪽(track 1)이 잡힌다
        self.assertEqual(events[0].status, ViolationStatus.DOUBLE_PARK)
        self.assertEqual(events[0].zone_id, "GEN-B")  # 침범당한 구역이 실제로 실린다

    def test_monitor_double_park_catches_large_vehicle_intruding_small_spot(self) -> None:
        """리뷰에서 발견된 회귀: 가해 차량이 피해 차량보다 훨씬 크면(트럭이 오토바이
        스팟을 덮는 경우), 옛 방식(차량 대 차량 비교, 가해 차량 자신이 분모)은
        가해 차량 면적이 커서 비율이 낮게 나와 못 잡았다. 이제는 피해 차량이
        점유한 구역 면적이 분모라 가해 차량 크기와 무관하게 잡힌다."""
        moto_spot = self.make_zone("GEN-MOTO", ZoneType.GENERAL, [(0.10, 0.10), (0.15, 0.10), (0.15, 0.20), (0.10, 0.20)])
        registry = ZoneRegistry([moto_spot])
        monitor = ViolationMonitor(registry, min_overlap_ratio=0.40, min_dwell_seconds=5.0, double_park_overlap_ratio=0.15)
        base_time = datetime(2026, 7, 27, 12, 0, 0, tzinfo=timezone.utc)

        moto_bbox = BoundingBox(0.10, 0.10, 0.15, 0.20)  # 자기 스팟에 정확히 주차
        truck_bbox = BoundingBox(0.06, 0.05, 0.40, 0.25)  # 몸집이 훨씬 큰 트럭이 스팟을 완전히 덮음

        monitor.update([VehicleBox(track_id=1, bbox=moto_bbox, confidence=0.9, frame_id=1, captured_at=base_time)])

        events = []
        for seconds in (6, 12):
            events = monitor.update(
                [
                    VehicleBox(track_id=1, bbox=moto_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                    VehicleBox(track_id=2, bbox=truck_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                ]
            )

        self.assertEqual(len(events), 1)
        self.assertEqual(events[0].track_id, 2)
        self.assertEqual(events[0].status, ViolationStatus.DOUBLE_PARK)
        self.assertEqual(events[0].zone_id, "GEN-MOTO")

    def test_monitor_double_park_not_flagged_when_victim_has_no_home_zone(self) -> None:
        """피해 후보가 어떤 스팟 구역과도 40% 이상 안 겹치는 애매한 위치에 있으면
        (홈 구역이 없으면), 그 차를 기준으로 다른 차를 이중주차로 판정하지 않는다."""
        spot_a = self.make_zone("GEN-A", ZoneType.GENERAL, [(0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)])
        registry = ZoneRegistry([spot_a])
        monitor = ViolationMonitor(registry, min_overlap_ratio=0.40, min_dwell_seconds=5.0, double_park_overlap_ratio=0.15)
        base_time = datetime(2026, 7, 27, 12, 0, 0, tzinfo=timezone.utc)

        ambiguous_bbox = BoundingBox(0.50, 0.50, 0.70, 0.70)  # 어떤 구역과도 안 겹침
        overlapping_bbox = BoundingBox(0.55, 0.55, 0.75, 0.75)  # ambiguous_bbox와 상당히 겹침

        monitor.update([VehicleBox(track_id=1, bbox=ambiguous_bbox, confidence=0.9, frame_id=1, captured_at=base_time)])

        events = []
        for seconds in (6, 12):
            events = monitor.update(
                [
                    VehicleBox(track_id=1, bbox=ambiguous_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                    VehicleBox(track_id=2, bbox=overlapping_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                ]
            )

        self.assertEqual(events, [])

    def test_monitor_double_park_respects_custom_threshold(self) -> None:
        """double_park_overlap_ratio를 높이면 약한 침범(20%)은 더 이상 안 잡힌다 —
        임계값이 실제로 동작함을 확인."""
        spot_a = self.make_zone("GEN-A", ZoneType.GENERAL, [(0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)])
        spot_b = self.make_zone("GEN-B", ZoneType.GENERAL, [(0.20, 0.0), (0.40, 0.0), (0.40, 0.3), (0.20, 0.3)])
        registry = ZoneRegistry([spot_a, spot_b])
        monitor = ViolationMonitor(registry, min_overlap_ratio=0.40, min_dwell_seconds=5.0, double_park_overlap_ratio=0.40)
        base_time = datetime(2026, 7, 27, 12, 0, 0, tzinfo=timezone.utc)

        intruder_bbox = BoundingBox(0.05, 0.0, 0.24, 0.3)  # GEN-B를 20%만 침범(0.40 임계값 미달)
        victim_bbox = BoundingBox(0.24, 0.0, 0.38, 0.3)

        monitor.update([VehicleBox(track_id=1, bbox=intruder_bbox, confidence=0.9, frame_id=1, captured_at=base_time)])

        events = []
        for seconds in (6, 12):
            events = monitor.update(
                [
                    VehicleBox(track_id=1, bbox=intruder_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                    VehicleBox(track_id=2, bbox=victim_bbox, confidence=0.9, frame_id=seconds, captured_at=base_time + timedelta(seconds=seconds)),
                ]
            )

        self.assertEqual(events, [])
```

- [ ] **Step 2: 테스트 실패 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_monitor_double_park_flags_whoever_intrudes_regardless_of_arrival_order -v`
Expected: FAIL (여전히 옛 시간순 로직이라 `events[0].track_id`가 1이 아니라 2로 나오거나, `zone_id`가 `None`으로 나옴)

- [ ] **Step 3: `_bbox_to_polygon` 삭제**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 198번째 줄부터 202번째 줄까지(빈 줄 포함, `def _bbox_to_polygon` 함수 전체와 그 앞뒤 빈 줄 하나씩)를 삭제한다. 삭제 후 195번째 줄(`overlap_ratio` 함수 끝, 단 Task 1에서 그 사이에 `zone_coverage_ratio`가 추가됐으므로 실제로는 `zone_coverage_ratio` 끝) 바로 다음 줄이 곧바로 `@dataclass(frozen=True)` / `class ParkingZone:` 로 이어지면 된다.

- [ ] **Step 4: `ViolationMonitor` 클래스 docstring 갱신**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 442번째 줄부터 456번째 줄까지(`class ViolationMonitor:`의 docstring 전체)를 아래로 교체:

```python
class ViolationMonitor:
    """트랙별 정차 시간과 구역 겹침을 누적해 신규 위반 이벤트만 골라낸다.

    동일 차량의 동일 사건은 종료(이동)될 때까지 하나로 통합한다(FR-PARK-010).
    새로 나타난 트랙은 첫 프레임부터 정차 중인 것으로 간주하는 단순화를
    적용했다. 실제로는 진입 직후 잠깐의 움직임을 무시해야 할 수 있으니
    현장 데이터로 검증 후 조정이 필요하다.

    통행로를 막는 "일반적인 이중주차"(차 여러 대의 진출입로를 막는 경우)는
    AISLE_BLOCK이 담당한다(구역 폴리곤만 있으면 판정 가능). 여기서 말하는
    DOUBLE_PARK는 그보다 좁은 케이스로, 차량이 이미 정차 중인 다른 차량이
    점유한 주차구역(스팟 폴리곤)을 침범하도록 주차하는 상황이다. 판정은
    시간순(누가 먼저 왔는지)이 아니라 순수하게 공간 정보(누구 자리를
    침범했는지)로만 한다 — 자기 홈 구역이 아닌, 이미 다른 차가 점유(§5.0
    캘리브레이션된 스팟)한 구역을 `double_park_overlap_ratio` 이상 덮으면
    그 차가 침범자로 판정된다. 이 방식은 피해 차량이 스팟 구역(zone) 안에
    있어야 동작한다 — 구역 밖(비주차구역)에 정차한 차량을 다른 차가 막는
    경우는 잡지 못한다(NO_PARKING_ZONE 미구현과 연결된 별도 한계).
    """
```

- [ ] **Step 5: `update()` 메서드 재작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 `update()` 메서드 전체(`_bbox_to_polygon` 삭제와 docstring 교체로 줄 번호가 이동했으므로, `def update(self, detections: Sequence[VehicleBox]) -> list[ViolationEvent]:` 로 시작해서 다음 메서드/함수 시작 전 `return events`로 끝나는 블록 전체)를 아래로 교체:

```python
    def update(self, detections: Sequence[VehicleBox]) -> list[ViolationEvent]:
        """한 프레임의 트랙 목록을 반영하고, 새로 발생한 위반 이벤트만 반환한다.

        정차 상태 갱신(1차) → 구역 겹침·홈 구역 계산(2차) → 위반 판정(3차)
        순으로 나눠서 처리한다. 이중주차 판정이 같은 프레임 안의 다른
        차량들이 점유한 구역을 참조하는데, 갱신/계산 순서에 따라 결과가
        달라지지 않도록 모든 트랙의 정차 상태와 구역 정보를 먼저 확정한
        뒤에 판정한다.
        """

        events: list[ViolationEvent] = []
        seen_ids: set[int] = set()

        for detection in detections:
            seen_ids.add(detection.track_id)
            state = self._tracks.get(detection.track_id)
            if state is None:
                state = TrackState(
                    track_id=detection.track_id,
                    last_bbox=detection.bbox,
                    last_seen_at=detection.captured_at,
                    stationary_since=detection.captured_at,
                )
                self._tracks[detection.track_id] = state
            else:
                # state.last_bbox는 "정차 시작 시점의 위치" 기준점으로 유지한다.
                # 매 프레임 갱신하면 프레임 간 이동량이 매번 movement_epsilon 이하일 때
                # 누적 이동거리가 커도 계속 "정지 상태"로 남는 문제가 생긴다(리뷰 반영).
                moved = _centroid_distance(state.last_bbox, detection.bbox) > self._movement_epsilon
                if moved:
                    state.stationary_since = detection.captured_at
                    state.last_bbox = detection.bbox
                    state.open_violation = ViolationStatus.NONE
                state.last_seen_at = detection.captured_at

        zone_overlaps_by_track: dict[int, list[ZoneOverlap]] = {}
        home_zone_by_track: dict[int, ZoneOverlap | None] = {}
        for detection in detections:
            overlaps = classify_zone_overlaps(
                detection.bbox, self._zones.all(), min_overlap_ratio=self._min_overlap_ratio
            )
            zone_overlaps_by_track[detection.track_id] = overlaps
            home_zone_by_track[detection.track_id] = _home_zone_overlap(overlaps)

        for detection in detections:
            state = self._tracks[detection.track_id]
            dwell_seconds = (detection.captured_at - state.stationary_since).total_seconds()

            blocked_zone: ZoneOverlap | None = None
            for other in detections:
                if other.track_id == detection.track_id:
                    continue
                other_home = home_zone_by_track[other.track_id]
                if other_home is None:
                    continue  # 그 차가 특정 스팟에 안정적으로 속해 있지 않으면 피해자 기준으로 못 삼는다
                other_state = self._tracks[other.track_id]
                other_dwell = (detection.captured_at - other_state.stationary_since).total_seconds()
                if other_dwell < self._min_dwell_seconds:
                    continue  # 그 차가 아직 확실히 자리잡은 상태가 아니면 침범 대상으로 안 본다
                intrusion_ratio = zone_coverage_ratio(other_home.zone, detection.bbox)
                if intrusion_ratio >= self._double_park_overlap_ratio and (
                    blocked_zone is None or intrusion_ratio > blocked_zone.ratio
                ):
                    blocked_zone = ZoneOverlap(other_home.zone, intrusion_ratio)

            overlaps = zone_overlaps_by_track[detection.track_id]
            status, zone, ratio = classify_violation(
                overlaps,
                dwell_seconds=dwell_seconds,
                min_dwell_seconds=self._min_dwell_seconds,
                blocked_zone=blocked_zone,
            )

            if status not in (ViolationStatus.NONE, ViolationStatus.OBSERVING) and status != state.open_violation:
                events.append(
                    ViolationEvent(
                        track_id=detection.track_id,
                        plate_number=state.plate_number,
                        status=status,
                        zone_id=zone.zone_id if zone else None,
                        zone_type=zone.zone_type if zone else None,
                        overlap_ratio=ratio,
                        dwell_seconds=dwell_seconds,
                        detected_at=detection.captured_at,
                    )
                )
            if status != ViolationStatus.OBSERVING:
                state.open_violation = status

        # 이번 프레임에 보이지 않는 트랙은 화면 밖으로 나간 것으로 보고 상태를 정리한다.
        for missing_id in set(self._tracks) - seen_ids:
            del self._tracks[missing_id]

        return events
```

- [ ] **Step 6: 새 테스트 4개 통과 확인**

Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.test_monitor_double_park_flags_whoever_intrudes_regardless_of_arrival_order jetson_vehicle_tracking_baseline.BaselineLogicTests.test_monitor_double_park_catches_large_vehicle_intruding_small_spot jetson_vehicle_tracking_baseline.BaselineLogicTests.test_monitor_double_park_not_flagged_when_victim_has_no_home_zone jetson_vehicle_tracking_baseline.BaselineLogicTests.test_monitor_double_park_respects_custom_threshold -v`
Expected: 4개 다 PASS

- [ ] **Step 7: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "fix(ai): 이중주차 판정을 시간순 귀책 대신 구역 침범 기준으로 교체 269

- 차량 대 차량 바운딩박스 비교(_bbox_to_polygon) 제거
- 가해 차량 크기에 좌우되던 비율 계산을 구역 자기 면적 기준(zone_coverage_ratio)으로 교체
- '먼저 온 차는 무죄' 시간순 귀책 로직 제거, 홈 구역 침범 여부로 판정"
```

---

### Task 5: 전체 회귀 테스트 실행 + CLI 도움말 갱신

**배경**: 새 로직이 기존 AISLE_BLOCK/RESTRICTED_ZONE/LINE_CROSS 테스트를 깨뜨리지 않는지 확인하고, `--double-park-overlap-ratio` CLI 도움말 문구를 새 의미(차량 대 차량 → 차량 대 상대방 구역)에 맞게 다듬는다.

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py:771`(CLI 도움말 문구, 실제 줄 번호는 앞선 태스크들로 인해 이동했을 수 있으니 `--double-park-overlap-ratio` 문자열로 찾는다)

**Interfaces:**
- 없음(도움말 문구만 수정, 동작 변경 없음)

- [ ] **Step 1: 전체 self-test 실행**

Run: `python ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: 마지막 줄이 `{"errors": 0, "failures": 0, "status": "SUCCESS", "tests_run": N}` (269 시작 시점 기존 21개 - Task 4에서 삭제한 3개 + Task 1/2/4에서 추가한 신규 10개 = 28개, 정확한 숫자는 실행 결과로 최종 확인)

- [ ] **Step 2: 실패하는 항목이 있으면 원인 파악 후 수정**

`--self-test` 출력에서 FAIL/ERROR가 있으면 해당 테스트 이름으로 개별 실행해서 트레이스백을 확인한다:
Run: `cd ai/tracking && python -m unittest jetson_vehicle_tracking_baseline.BaselineLogicTests.<실패한_테스트명> -v`

- [ ] **Step 3: CLI 도움말 문구 갱신**

`ai/tracking/jetson_vehicle_tracking_baseline.py`에서 `--double-park-overlap-ratio` 인자 정의를 찾아:

```python
    parser.add_argument("--double-park-overlap-ratio", type=float, default=0.15, help="다른 차량과의 겹침 기반 이중주차 판정 임계값(구역 겹침보다 낮게 잡음).")
```

아래로 교체:

```python
    parser.add_argument("--double-park-overlap-ratio", type=float, default=0.15, help="이중주차 판정 임계값 — 다른 차량이 점유한 주차구역을 이 비율 이상 침범하면 위반(구역 겹침 임계값보다 낮게 잡음, 현장 데이터로 재검증 필요).")
```

- [ ] **Step 4: 전체 self-test 재실행으로 최종 확인**

Run: `python ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: `{"errors": 0, "failures": 0, "status": "SUCCESS", ...}`

- [ ] **Step 5: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "docs(ai): 이중주차 CLI 도움말을 구역 기반 판정 의미로 갱신 269"
```

---

### Task 6: `feature/ai/263-double-park` 브랜치로 반영 준비

**배경**: 이 브랜치(`feature/ai/269-double-park-zone-fix`)는 `feature/ai/263-double-park` 위에 쌓은 것이다. 269의 커밋들을 263 브랜치(jinmiri 님 소유)로 병합하려면, 원격에 올리기 전에 jinmiri 님과 조율이 필요하다(이 플랜 실행 전 이미 안내함).

**Files:** 없음(git 작업만)

- [ ] **Step 1: 원격에 브랜치 올리기 전 상태 재확인**

Run: `git status --short && git log origin/feature/ai/263-double-park..HEAD --oneline`
Expected: 이번 플랜에서 만든 커밋들(Task 1~5)만 나열됨, working tree clean

- [ ] **Step 2: jinmiri 님과 조율 후 원격에 푸시**

(사람이 직접 확인 후 실행 — 자동 실행하지 않음)

```bash
git push -u origin feature/ai/269-double-park-zone-fix
```

- [ ] **Step 3: jinmiri 님 263 브랜치로의 병합 방식 결정**

263 브랜치에 직접 merge/cherry-pick 하거나, 269를 263으로 향하는 작은 MR로 열어서 리뷰 후 반영한다(팀 컨벤션에 맞게 결정 — 이 플랜 범위 밖).

---

## Self-Review 체크리스트

- **스펙 커버리지**: 리뷰에서 확인된 두 치명적 결함(비율 계산 방향 오류 → Task 1, 시간순 귀책 오류 → Task 2/4) 모두 태스크로 커버됨. 부가적으로 발견됐던 "DOUBLE_PARK 이벤트에 zone 정보 없음" 문제도 Task 3에서 함께 해결됨(스키마 변경 없이 기존 `zone_id`/`zone_type` 필드 재활용).
- **스코프 밖으로 명시적으로 뺀 것**: `NO_PARKING_ZONE` 미구현, `LINE_CROSS`의 `LINE_VIOLATION`/`MULTI_SPOT` 분리, `ViolationEvent`에 피해 차량 track_id/plate 필드 추가(백엔드 계약 변경 필요) — 이 세 가지는 별도 티켓/브랜치로 진행.
- **플레이스홀더 스캔**: 전 태스크의 코드 블록에 TBD/TODO 없음, 모든 테스트 값은 실제로 실행해 검증됨(zone_coverage_ratio 수치, 판정 결과 모두 스크립트로 재현 확인).
- **타입/시그니처 일관성**: `classify_violation`의 `blocked_zone: ZoneOverlap | None`이 Task 3(정의)과 Task 4(호출부) 양쪽에서 동일하게 사용됨. `zone_coverage_ratio(zone: ParkingZone, bbox: BoundingBox) -> float`, `_home_zone_overlap(overlaps: Sequence[ZoneOverlap]) -> ZoneOverlap | None` 모두 Task 1/2(정의)와 Task 4(호출부)에서 일치.
