# MR 319 리뷰 후속 수정 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `feature/ai/319-ev-overstay`의 리뷰 잔여 지적사항(C-1 절반, C-2 방향 오류, C-3 기록, I-3 일부, I-7)을 닫아 EV_OVERSTAY가 현장에서 실제로 발화하게 만든다.

**Architecture:** EV 시간 초과 판정이 쓰는 시계를 "연속 무이동 시간"(`stationary_since`)에서 "홈 구역 점유 시간"(`zone_occupied_since`)으로 분리하고, 트랙 재결합을 `track_id` 일치가 아니라 중심점 근접으로 바꾼다. `zone_type`은 `EV_FAST`/`EV_SLOW`로 되돌린다. 파일 하나(`ai/tracking/jetson_vehicle_tracking_baseline.py`)에 집중된 변경이고, 새 파일은 pytest 래퍼 하나뿐이다.

**Tech Stack:** Python 3.12, 표준 라이브러리 `unittest`(파일 내장 self-test), pytest(팀 표준 러너), Ultralytics YOLO + ByteTrack(런타임 의존, 테스트에서는 미사용)

**설계 문서:** [2026-07-30-mr-319-review-followup-design.md](../specs/2026-07-30-mr-319-review-followup-design.md)
**리뷰 문서:** [2026-07-30-mr-319-ev-overstay-review.md](../reviews/2026-07-30-mr-319-ev-overstay-review.md)

## Global Constraints

- 베이스 커밋은 `origin/feature/ai/319-ev-overstay` (`56e3bb8`). `develop`이 아니다.
- 이 계획의 모든 라인 번호는 `56e3bb8` 기준이다. 앞 태스크의 편집으로 번호가 밀리므로, 라인 번호는 위치를 찾는 힌트로만 쓰고 **실제 매칭은 인용된 코드 문자열로** 한다.
- 커밋 메시지는 리포 관례를 따른다: `<type>(ai): <한글 요약>` + 본문 + 마지막 줄에 `319`.
- **hot path에 로깅·메모리 할당을 추가하지 않는다.** 리뷰가 이 파일의 강점으로 꼽은 성질이다.
- 기존 테스트를 삭제하지 않는다. 동작 변경으로 깨지는 테스트는 "왜 이 기대값이 바뀌는 게 맞는지" 주석과 함께 수정한다.
- 파이썬 실행 파일: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe` (worktree에는 `.venv`가 없다 — gitignore 대상이라 워크트리에 복사되지 않는다. 메인 체크아웃의 venv를 쓴다.)
- 범위 밖: I-1, I-2, I-5, I-6, I-8, I-9, 파일 분해. 손대지 않는다.

---

## Prerequisites: 작업 공간 준비

현재 워킹트리는 `feature/ai/372-zone-annotator`이고 **스테이징된 파일 4개**가 있다. 절대 건드리지 않는다.

- [ ] **P1: 원격 상태 확인**

```bash
cd /c/kiddo/ssafy/pjt1
git fetch origin
git log --oneline -1 origin/feature/ai/319-ev-overstay
```

기대: `56e3bb8 fix(ai): dwell_reunification_seconds를 CLI 옵션으로 노출`

다른 해시가 나오면 **멈추고 사람에게 보고한다** — 그 사이 누가 푸시했다는 뜻이고, 이 계획의 라인 번호와 전제가 어긋난다.

- [ ] **P2: worktree 생성**

```bash
cd /c/kiddo/ssafy/pjt1
git worktree add -b feature/ai/319-ev-overstay-review-fix \
    /c/kiddo/ssafy/pjt1-319-review-fix origin/feature/ai/319-ev-overstay
cd /c/kiddo/ssafy/pjt1-319-review-fix
git log --oneline -1
```

기대: `56e3bb8 ...`

- [ ] **P3: 기준선 확인 — 지금 전부 통과하는지**

```bash
cd /c/kiddo/ssafy/pjt1-319-review-fix
/c/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe \
    ai/tracking/jetson_vehicle_tracking_baseline.py --self-test 2>&1 | tail -3
```

기대: `Ran 67 tests` / `OK` / `{"errors": 0, "failures": 0, "status": "SUCCESS", "tests_run": 67}`

67이 아니면 멈추고 보고한다.

**이후 모든 명령은 `/c/kiddo/ssafy/pjt1-319-review-fix`에서 실행한다.**

자주 쓰는 명령을 미리 정의한다(계획 안에서 `$PY`, `$SELFTEST`로 참조):

```bash
PY=/c/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe
SELFTEST="$PY ai/tracking/jetson_vehicle_tracking_baseline.py --self-test"
```

단일 테스트 실행:

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.<테스트명> -v; cd ../..
```

---

## Task 1: C-2 — `EV_FAST`/`EV_SLOW` 복원 + `EV_ZONE_TYPES` 상수화

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` — `:22`, `:105-125`, `:276`, `:372`, `:435`, `:479-490`, 테스트 12곳

**Interfaces:**
- Consumes: 없음 (첫 태스크)
- Produces:
  - `ZoneType.EV_FAST`, `ZoneType.EV_SLOW` (enum 멤버, `ZoneType.EV_CHARGING`은 삭제됨)
  - `EV_ZONE_TYPES: frozenset[ZoneType]` — 모듈 레벨 상수. Task 3이 `classify_violation` 안에서 쓴다.
  - `RESTRICTED_ZONE_TYPES`, `_SPOT_ZONE_TYPES` — 이름·타입 그대로, 구성만 `EV_ZONE_TYPES`에서 파생

### 배경

`d0f7b85`가 AI를 `EV_CHARGING` 하나로 통합했으나, 주차구역 계약 설계 §5.2가 그보다 앞서 DB를 `EV_FAST`/`EV_SLOW`로 확장하고 `EV_CHARGING`을 제거하기로 확정했다. 진행 중인 `feature/ai/372-zone-annotator`도 `EV_FAST`/`EV_SLOW`를 쓴다. 되돌린다.

- [ ] **Step 1: 실패하는 테스트 2개 작성**

`BaselineLogicTests` 안, `test_ev_overstay_not_flagged_when_allowed_minutes_unset`(`:1690` 부근) 바로 뒤에 추가한다.

```python
    def test_ev_overstay_applies_to_ev_slow_zone(self) -> None:
        """완속 충전구역(EV_SLOW)도 급속(EV_FAST)과 똑같이 시간 초과를 판정한다.

        기존 테스트가 EV_FAST만 다뤄서, EV 구역 집합에서 EV_SLOW를 빼도 전부
        통과하는 상태였다(319 리뷰 §8).
        """
        zone = self.make_zone(
            "EV-02", ZoneType.EV_SLOW, [(0.0, 0.0), (0.3, 0.0), (0.3, 0.3), (0.0, 0.3)], allowed_minutes=120.0
        )
        bbox = BoundingBox(0.05, 0.05, 0.25, 0.25)
        overlaps = classify_zone_overlaps(bbox, [zone], min_overlap_ratio=0.40)
        status, hit_zone, _ratio = classify_violation(
            overlaps, dwell_seconds=7300.0, min_dwell_seconds=600.0
        )
        self.assertEqual(status, ViolationStatus.EV_OVERSTAY)
        self.assertEqual(hit_zone.zone_id, "EV-02")

    def test_zone_registry_from_file_accepts_all_zone_types(self) -> None:
        """zones 파일이 담을 수 있는 zone_type 6종을 고정하고, 백엔드 현행 구현이
        쓰는 EV_CHARGING은 거부한다는 것을 명시한다.

        `GET /api/hw/parking-zones`가 아직 Not started라 실제 응답과 대조하는
        테스트는 만들 수 없다(319 리뷰 C-2). 그 API가 생기기 전까지 이 테스트가
        계약의 유일한 기계적 고정점이다.
        """
        expected = ["GENERAL", "DISABLED", "EV_FAST", "EV_SLOW", "AISLE", "ENTRY_EXIT"]
        self.assertEqual(sorted(item.value for item in ZoneType), sorted(expected))

        square = [[0.0, 0.0], [0.2, 0.0], [0.2, 0.2], [0.0, 0.2]]
        with tempfile.TemporaryDirectory() as tmp_dir:
            path = Path(tmp_dir) / "zones.json"
            path.write_text(
                json.dumps(
                    {"zones": [{"zone_id": f"Z-{index}", "zone_type": value, "polygon": square}
                               for index, value in enumerate(expected)]}
                ),
                encoding="utf-8",
            )
            registry = ZoneRegistry.from_file(path)
            self.assertEqual(len(registry.all()), len(expected))

            path.write_text(
                json.dumps({"zones": [{"zone_id": "EV-01", "zone_type": "EV_CHARGING", "polygon": square}]}),
                encoding="utf-8",
            )
            with self.assertRaises(BaselineError):
                ZoneRegistry.from_file(path)
```

- [ ] **Step 2: 실패 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_ev_overstay_applies_to_ev_slow_zone -v; cd ../..
```

기대: `AttributeError: EV_SLOW` (또는 `type object 'ZoneType' has no attribute 'EV_SLOW'`)

- [ ] **Step 3: `ZoneType`과 구역 타입 상수 교체**

`:105-125`를 통째로 아래로 바꾼다.

```python
class ZoneType(str, Enum):
    """주차구역 종류. §5.0: 설치 시 관리자가 폴리곤과 함께 1회 등록한다."""

    GENERAL = "GENERAL"
    DISABLED = "DISABLED"
    EV_FAST = "EV_FAST"
    EV_SLOW = "EV_SLOW"
    AISLE = "AISLE"
    ENTRY_EXIT = "ENTRY_EXIT"


# "전기차 충전구역이란 무엇인가"의 단일 정의. 이 질문을 하는 곳이 세 군데
# (RESTRICTED_ZONE_TYPES, _SPOT_ZONE_TYPES, classify_violation의 시간 초과
# 검사)라 상수 하나로 모은다 — 값이 늘거나 줄면 여기만 고치면 된다.
EV_ZONE_TYPES = frozenset({ZoneType.EV_FAST, ZoneType.EV_SLOW})
# 전용구역(장애인/전기차) 점유는 위반 의심으로 표시한다. 실제 등록 차량
# 여부는 서버 조회로 확정하며 이 파일의 책임 범위가 아니다.
#
# (319 리뷰 재검토, C-2) 백엔드 구현·DB·프론트는 현재 EV_CHARGING 하나만
# 쓰지만 값을 거기 맞추지 않는다 — 주차구역 계약 설계 §5.2가 DB를
# EV_FAST/EV_SLOW로 확장하고 EV_CHARGING을 ENUM에서 제거하기로 확정했고,
# 급속/완속별 허용 시간 차등(FR-EV-009)은 값을 하나로 합치면 표현할 수 없다.
# 백엔드 V2 마이그레이션이 선행돼야 이 계약이 완성된다(후속 이슈).
RESTRICTED_ZONE_TYPES = frozenset({ZoneType.DISABLED}) | EV_ZONE_TYPES
# 입출차 감지용 참고 구역은 주차 위반 판정 대상에서 제외한다.
IGNORED_ZONE_TYPES_FOR_PARKING = frozenset({ZoneType.ENTRY_EXIT})
```

- [ ] **Step 4: `_SPOT_ZONE_TYPES`(`:372`) 교체**

```python
_SPOT_ZONE_TYPES = frozenset({ZoneType.GENERAL, ZoneType.DISABLED}) | EV_ZONE_TYPES
```

- [ ] **Step 5: 판정부(`:479-490`)의 EV 검사와 주석 교체**

`if item.zone.zone_type is ZoneType.EV_CHARGING`를 아래로 바꾸고, 바로 위 주석의 `EV_CHARGING`을 `EV 충전구역`으로 고친다.

```python
    # (리뷰 반영, I-4/319) 정상 배치라면 전용구역끼리 겹치지 않아야 하지만, 캘리브레이션
    # 오차 등으로 두 전용구역이 겹치는 경우 겹침 비율이 더 높은 쪽(overlaps 정렬 순서상
    # 첫 번째, 위 restricted)만 보면 그 구역이 EV 충전구역이 아닐 때 실제로는 시간
    # 초과 중인 EV 구역이 영구히 가려진다(재현 확인됨) — 겹치는 전용구역 전체에서
    # 시간 초과 중인 구역이 있는지 먼저 확인한다.
    overstayed_restricted = next(
        (
            item
            for item in restricted_overlaps
            if item.zone.zone_type in EV_ZONE_TYPES
            and item.zone.allowed_minutes is not None
            and dwell_seconds >= item.zone.allowed_minutes * 60.0
        ),
        None,
    )
```

- [ ] **Step 6: docstring 3곳의 `EV_CHARGING` 표기 교체**

| 위치 | 현재 | 변경 |
| --- | --- | --- |
| `:22` (모듈 docstring) | `전기차 충전구역(EV_CHARGING)은` | `전기차 충전구역(EV_FAST/EV_SLOW)은` |
| `:276` (`ParkingZone` docstring) | `(EV_CHARGING)의 장기 점유` | `(EV_FAST/EV_SLOW)의 장기 점유` |
| `:435` (`classify_violation` docstring) | `설정 안 된 구역이나 EV_CHARGING이 아닌 구역에는` | `설정 안 된 구역이나 EV 충전구역이 아닌 구역에는` |

- [ ] **Step 7: 기존 테스트의 `EV_CHARGING`을 `EV_FAST`로 되돌리기**

`ZoneType.EV_CHARGING` → `ZoneType.EV_FAST` (9곳: `:1617`, `:1628`, `:1644`, `:1657`, `:1676`, `:1692`, `:2142`, `:2168`, `:2225`)
`"zone_type": "EV_CHARGING"` → `"zone_type": "EV_FAST"` (3곳: `:2761`, `:2803`, `:2827`)
테스트 docstring/주석의 서술 2곳(`:2221`, `:2229`)도 `EV_CHARGING` → `EV 충전구역`.

일괄 치환 후 남은 것이 없는지 확인한다. Step 1에서 새로 넣은 `test_zone_registry_from_file_accepts_all_zone_types`의 `"EV_CHARGING"`(거부 대상)은 남아야 한다.

```bash
grep -n "EV_CHARGING" ai/tracking/jetson_vehicle_tracking_baseline.py
```

기대: 2건만 남는다 — `RESTRICTED_ZONE_TYPES` 위 주석의 설명, `test_zone_registry_from_file_accepts_all_zone_types`의 거부 케이스.

- [ ] **Step 8: 전체 self-test 통과 확인**

```bash
$SELFTEST 2>&1 | tail -3
```

기대: `Ran 69 tests` / `OK` (67 + 신규 2)

- [ ] **Step 9: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "$(cat <<'EOF'
revert(ai): EV 구역 타입을 EV_FAST/EV_SLOW로 되돌리고 EV_ZONE_TYPES로 모음

d0f7b85에서 백엔드 현행 구현에 맞춰 EV_CHARGING 하나로 합쳤으나, 주차구역
계약 설계 §5.2가 그보다 앞서 DB를 EV_FAST/EV_SLOW로 확장하고 EV_CHARGING을
ENUM에서 제거하기로 확정한 상태였다. 급속/완속별 허용 시간 차등(FR-EV-009)은
값을 하나로 합치면 표현할 수 없고, 진행 중인 372번(zone annotator)도
EV_FAST/EV_SLOW를 쓴다 — 이대로 머지되면 372가 깨진다.

되돌리면서 리뷰 Minor 1(EV_ZONE_TYPES 상수화)을 함께 처리했다. EV 타입이
다시 둘이 되므로 세 군데 흩어진 정의를 상수 하나로 모을 실익이 생겼다.

EV_SLOW 판정 테스트와 zone_type 6종 계약 테스트를 추가했다 — 기존에는
EV_FAST만 테스트돼 EV 집합에서 EV_SLOW를 빼도 전부 통과했다.

백엔드 V2 마이그레이션 요청이 선행돼야 이 계약이 완성된다(후속 이슈).

319
EOF
)"
```

---

## Task 2: I-3 `bool` 거부 + I-4 docstring + C-3 결정 기록

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` — `:1-40`(모듈 docstring), `:318-320`, `:423-430`(`classify_violation` docstring)

**Interfaces:**
- Consumes: Task 1의 `EV_ZONE_TYPES` (docstring 서술에서만 참조)
- Produces: 없음 (동작 계약 변경 없음, `bool` 입력이 거부되는 것만 추가)

- [ ] **Step 1: 실패하는 테스트 2개 작성**

`test_zone_registry_from_file_rejects_non_finite_allowed_minutes`(`:2815` 부근) 바로 뒤에 추가한다.

```python
    def test_zone_registry_from_file_rejects_bool_allowed_minutes(self) -> None:
        """allowed_minutes에 bool이 오면 거부한다(319 리뷰 I-3).

        float(True)는 1.0이라 유한한 양수 검사를 통과한다 — 그러면 명백한
        설정 오기가 "1분 허용"이라는 엉뚱한 정책으로 조용히 적용된다.
        """
        with tempfile.TemporaryDirectory() as tmp_dir:
            path = Path(tmp_dir) / "zones.json"
            path.write_text(
                json.dumps(
                    {
                        "zones": [
                            {
                                "zone_id": "EV-01",
                                "zone_type": "EV_FAST",
                                "polygon": [[0.0, 0.0], [0.2, 0.0], [0.2, 0.2], [0.0, 0.2]],
                                "allowed_minutes": True,
                            }
                        ]
                    }
                ),
                encoding="utf-8",
            )
            with self.assertRaises(BaselineError):
                ZoneRegistry.from_file(path)

    def test_zone_registry_from_file_rejects_infinite_allowed_minutes(self) -> None:
        """allowed_minutes = Infinity도 NaN과 같은 이유로 거부한다(319 리뷰 I-3).

        json.loads가 비표준 Infinity 리터럴을 float('inf')로 파싱하는데,
        dwell >= inf는 항상 False라 EV_OVERSTAY가 조용히 영구 비활성화된다.
        """
        with tempfile.TemporaryDirectory() as tmp_dir:
            path = Path(tmp_dir) / "zones.json"
            path.write_text(
                json.dumps(
                    {
                        "zones": [
                            {
                                "zone_id": "EV-01",
                                "zone_type": "EV_FAST",
                                "polygon": [[0.0, 0.0], [0.2, 0.0], [0.2, 0.2], [0.0, 0.2]],
                                "allowed_minutes": float("inf"),
                            }
                        ]
                    }
                ),
                encoding="utf-8",
            )
            with self.assertRaises(BaselineError):
                ZoneRegistry.from_file(path)
```

- [ ] **Step 2: 실패 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_registry_from_file_rejects_bool_allowed_minutes -v; cd ../..
```

기대: `FAILED` — `BaselineError not raised`
(`..._rejects_infinite_...`는 이미 통과한다. Infinity는 현재 코드도 막는다 — 테스트만 없었다.)

- [ ] **Step 3: `_parse_zone`에 `bool` 거부 추가**

`:318`의 `allowed_minutes_raw = item.get("allowed_minutes")` 바로 뒤에 삽입한다.

```python
            allowed_minutes_raw = item.get("allowed_minutes")
            if isinstance(allowed_minutes_raw, bool):
                # (319 리뷰 재검토, I-3) bool은 int의 하위 타입이라 float(True) -> 1.0으로
                # 조용히 통과한다. 아래 유한 양수 검사도 못 막는다.
                raise BaselineError(f"allowed_minutes에 bool을 쓸 수 없습니다: {item!r}")
            allowed_minutes = None if allowed_minutes_raw is None else float(allowed_minutes_raw)
```

`BaselineError`는 `RuntimeError` 하위라 이 `try`가 잡는 `(KeyError, ValueError, TypeError)`에 걸리지 않고 그대로 전파된다.

- [ ] **Step 4: 통과 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_registry_from_file_rejects_bool_allowed_minutes \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_zone_registry_from_file_rejects_infinite_allowed_minutes -v; cd ../..
```

기대: `Ran 2 tests` / `OK`

- [ ] **Step 5: I-4 — `classify_violation` docstring에 우선순위 예외 명시**

`:423-425`의 우선순위 문단 바로 뒤에 한 문단을 넣는다.

```python
    EV_OVERSTAY는 이 우선순위에 예외가 하나 있다 — 겹치는 전용구역이 둘 이상일
    때(예: 장애인 구역과 EV 구역이 붙어 있고 캘리브레이션 오차로 겹침),
    **겹침 비율이 더 높은 쪽이 DISABLED여도 시간 초과 중인 EV 구역이 있으면
    EV_OVERSTAY를 보고한다**(319 리뷰 I-4). "비율이 가장 높은 전용구역"이
    아니라 "겹치는 전용구역 전체"에서 시간 초과를 찾기 때문이다.
```

- [ ] **Step 6: C-3 — 모듈 docstring에 판정 주체 결정 기록**

모듈 docstring의 "장애인/전기차 구역의 '등록 차량 여부' 서버 조회" 항목(`:19-27` 부근) 끝에 이어 붙인다.

```
  허용 시간 초과 판정을 서버가 아니라 엣지에서 수행하기로 결정했다(319 리뷰
  C-3). AI 설계 스펙 §6은 원래 "엣지는 점유 시작 시각만 기록하고 판단은 서버"
  였으나, 파일럿 검증에 바로 쓸 수 있는 쪽을 택했다. 서버도 같은 판정 수단을
  갖고 있으므로(parking_zones.allowed_minutes, ParkingEventType.EV_OVERSTAY,
  NotificationType.EV_OVERSTAY) **백엔드 쪽에 중복 발행 억제가 필요하다** —
  양쪽이 각자 판정하면 같은 상황에 이벤트·알림이 두 번 나간다.
```

- [ ] **Step 7: 전체 self-test 통과 확인**

```bash
$SELFTEST 2>&1 | tail -3
```

기대: `Ran 71 tests` / `OK`

- [ ] **Step 8: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "$(cat <<'EOF'
fix(ai): allowed_minutes bool 거부 및 EV_OVERSTAY 판정 근거 문서화

리뷰 I-3의 나머지 절반. math.isfinite는 34ff5fd에서 들어갔으나 bool이
남아 있었다 — bool은 int의 하위 타입이라 float(True) -> 1.0으로 유한 양수
검사를 통과한다. 명백한 설정 오기가 "1분 허용" 정책으로 조용히 적용된다.
Infinity 거부는 이미 동작하지만 테스트가 없어 함께 추가했다.

I-4: 겹침 비율이 더 높은 DISABLED 구역이 있어도 EV 시간 초과가 우선한다는
판단을 classify_violation docstring에 명시했다. 코드를 읽지 않으면 알 수 없다.

C-3: 허용 시간 초과 판정을 엣지에서 수행하기로 한 결정과, 그 결과 백엔드
쪽에 중복 발행 억제가 필요하다는 점을 모듈 docstring에 남겼다.

319
EOF
)"
```

---

## Task 3: C-1 (1/2) — 점유 시계 분리와 `open_violation` 리셋 조건

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` — `:539-547`(`TrackState`), `:411-420`(시그니처), `:482-490`(EV 검사), `:869-876`(`moved` 처리), `:882-905`(첫 계산 루프), `:966-975`(호출부)

**Interfaces:**
- Consumes: Task 1의 `EV_ZONE_TYPES`
- Produces:
  - `TrackState.occupied_zone_id: str | None`, `TrackState.zone_occupied_since: datetime | None`
  - `classify_violation(..., occupancy_seconds: float | None = None)` — 키워드 전용, `None`이면 `dwell_seconds`로 폴백
  - `ViolationMonitor.update()` 내부 지역 변수 `occupancy_by_track: dict[int, float]`

### 배경

`stationary_since`는 ① 앵커 대비 `movement_epsilon` 초과 이동, ② 트랙 삭제로 리셋된다. 60~120분 임계값에서는 이 리셋이 상시 발생해 EV_OVERSTAY가 발화하지 않거나 중복 발행된다. 이 태스크는 ①을 닫는다(②③은 Task 4).

- [ ] **Step 1: 실패하는 테스트 2개 작성**

`test_monitor_ev_overstay_not_masked_by_higher_ratio_overlapping_restricted_zone`(`:2216` 부근) 뒤에 추가한다.

```python
    def test_ev_overstay_clock_survives_sub_threshold_jitter(self) -> None:
        """같은 구역 안에서 미세 이동이 일어나도 EV 점유 시계가 리셋되지 않는다
        (319 리뷰 C-1, 최우선).

        수정 전에는 앵커 대비 movement_epsilon을 넘는 이동 한 번에
        stationary_since가 0으로 돌아가, EV_OVERSTAY -> RESTRICTED_ZONE으로
        강등 재발행된 뒤 다시 EV_OVERSTAY가 발행됐다(재현 확인). 같은 차·같은
        자리에 대한 중복 발행이라 FR-PARK-010 위반이다.
        """
        zone = self.make_zone(
            "EV-01", ZoneType.EV_FAST, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)], allowed_minutes=1.0
        )
        registry = ZoneRegistry([zone])
        monitor = ViolationMonitor(
            registry, min_overlap_ratio=0.40, min_dwell_seconds=10.0, movement_epsilon=0.01
        )
        anchor = BoundingBox(0.05, 0.05, 0.25, 0.25)
        nudged = BoundingBox(0.064, 0.064, 0.264, 0.264)  # 앵커 대비 0.014 > movement_epsilon
        base_time = datetime(2026, 7, 30, 12, 0, 0, tzinfo=timezone.utc)

        seen: list[ViolationStatus] = []
        for seconds, bbox in ((0, anchor), (10, anchor), (61, anchor), (71, nudged), (85, nudged), (135, nudged)):
            for event in monitor.update(
                [VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=seconds,
                            captured_at=base_time + timedelta(seconds=seconds))]
            ):
                seen.append(event.status)

        self.assertEqual(seen, [ViolationStatus.RESTRICTED_ZONE, ViolationStatus.EV_OVERSTAY])

    def test_open_violation_survives_sub_threshold_jitter(self) -> None:
        """미세 이동으로 정차 시계가 리셋돼도 '이미 발행한 사건'은 유지된다.

        open_violation 리셋을 moved가 아니라 홈 구역 변경에 연동한 결과다
        (319 리뷰 C-1). 홈 구역이 그대로면 같은 사건이 계속되는 중이다.
        """
        zone = self.make_zone("DIS-01", ZoneType.DISABLED, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)])
        registry = ZoneRegistry([zone])
        monitor = ViolationMonitor(
            registry, min_overlap_ratio=0.40, min_dwell_seconds=10.0, movement_epsilon=0.01
        )
        anchor = BoundingBox(0.05, 0.05, 0.25, 0.25)
        nudged = BoundingBox(0.064, 0.064, 0.264, 0.264)
        base_time = datetime(2026, 7, 30, 12, 0, 0, tzinfo=timezone.utc)

        seen: list[ViolationStatus] = []
        for seconds, bbox in ((0, anchor), (10, anchor), (20, nudged), (40, nudged)):
            for event in monitor.update(
                [VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=seconds,
                            captured_at=base_time + timedelta(seconds=seconds))]
            ):
                seen.append(event.status)

        self.assertEqual(seen, [ViolationStatus.RESTRICTED_ZONE])
```

- [ ] **Step 2: 실패 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_ev_overstay_clock_survives_sub_threshold_jitter -v; cd ../..
```

기대: `FAILED` — 실제 값이 `[RESTRICTED_ZONE, EV_OVERSTAY, RESTRICTED_ZONE, EV_OVERSTAY]`

- [ ] **Step 3: `TrackState`에 점유 시계 필드 추가**

`:539-547`을 아래로 바꾼다.

```python
@dataclass
class TrackState:
    """트랙별 정차 상태를 프레임 간 유지하는 누적 상태 (가변)."""

    track_id: int
    last_bbox: BoundingBox
    last_seen_at: datetime
    stationary_since: datetime
    plate_number: str | None = None
    open_violation: ViolationStatus = ViolationStatus.NONE
    # (319 리뷰 재검토, C-1) 홈 구역 점유 시계. stationary_since와 분리한 이유는
    # EV_OVERSTAY가 재는 값이 "안 움직인 시간"이 아니라 "이 자리를 차지한
    # 시간"이기 때문이다 — 같은 자리에서 13px 흔들렸다고 2시간 타이머를 0으로
    # 되돌리면 기능이 현장에서 발화하지 않는다. 홈 구역이 바뀌거나 구역을
    # 벗어날 때만 리셋된다.
    occupied_zone_id: str | None = None
    zone_occupied_since: datetime | None = None
```

- [ ] **Step 4: `classify_violation` 시그니처와 EV 검사 수정**

`:411-420`의 시그니처 마지막에 인자를 추가한다.

```python
def classify_violation(
    overlaps: Sequence[ZoneOverlap],
    *,
    dwell_seconds: float,
    min_dwell_seconds: float,
    blocked_zone: ZoneOverlap | None = None,
    intruded_zone: ZoneOverlap | None = None,
    in_ignored_zone: bool = False,
    deferred_intrusion: bool = False,
    occupancy_seconds: float | None = None,
) -> tuple[ViolationStatus, ParkingZone | None, float]:
```

`:482`의 `overstayed_restricted` 계산을 아래로 바꾼다.

```python
    # (319 리뷰 재검토, C-1) EV 시간 초과만 "구역 점유 시간"으로 잰다.
    # dwell_seconds는 "연속 무이동 시간"이라 미세 이동/짧은 미탐지로 리셋되는데,
    # 60~120분 임계값에서는 그 리셋이 상시 발생해 기능이 발화하지 않는다.
    # occupancy_seconds를 안 넘기면 dwell_seconds로 폴백한다 — 이 함수를 직접
    # 부르는 단위 테스트가 많아서 둔 기본값이고, 실제 호출부는 ViolationMonitor
    # 하나뿐이며 항상 넘긴다.
    ev_elapsed_seconds = dwell_seconds if occupancy_seconds is None else occupancy_seconds
    overstayed_restricted = next(
        (
            item
            for item in restricted_overlaps
            if item.zone.zone_type in EV_ZONE_TYPES
            and item.zone.allowed_minutes is not None
            and ev_elapsed_seconds >= item.zone.allowed_minutes * 60.0
        ),
        None,
    )
```

- [ ] **Step 5: EV 시간 초과를 `min_dwell_seconds` 게이트보다 앞으로**

`:492`의 `if dwell_seconds < min_dwell_seconds:` 블록 **바로 앞**에 아래를 넣는다.

```python
    # (319 리뷰 재검토, C-1) 점유 시계가 허용 시간을 넘겼으면 최소 정차 시간
    # 게이트보다 먼저 확정한다. 게이트가 dwell_seconds(연속 무이동)를 쓰는데,
    # 미세 이동이 min_dwell_seconds보다 잦으면 dwell이 영영 게이트를 못 넘어
    # 2시간을 점유해도 OBSERVING에 머문다. 허용 시간(운영값 60~120분)을 넘긴
    # 점유는 그 자체로 "정착했다"는 판단에 충분하다.
    #
    # allowed_minutes를 min_dwell_seconds보다 작게 설정하면 이 분기가 게이트를
    # 실질적으로 무력화한다 — 그건 설정 오류이고 별도 지적사항(I-1)이다.
    if overstayed_restricted is not None:
        return ViolationStatus.EV_OVERSTAY, overstayed_restricted.zone, overstayed_restricted.ratio
```

기존의 `if overstayed_restricted is not None:` 분기(`:507-508`, AISLE/DOUBLE_PARK 뒤)는 **삭제한다.** 두 곳에 남으면 우선순위가 이중으로 정의된다.

> **주의 — 우선순위가 바뀐다.** 이 이동으로 EV_OVERSTAY가 AISLE_BLOCK·DOUBLE_PARK보다 앞선다. 기존 docstring(`:423-425`)의 우선순위 서술과 Task 2에서 넣은 예외 문단을 함께 고쳐야 한다. 아래 Step 6에서 처리한다.

- [ ] **Step 6: 우선순위 docstring 갱신**

`:423-425`의 우선순위 문장을 아래로 바꾼다.

```python
    여러 조건이 동시에 걸리면 전기차 충전구역 장기 점유(EV_OVERSTAY) >
    통행 방해(AISLE_BLOCK) > 이중주차(DOUBLE_PARK) > 전용구역 점유
    (RESTRICTED_ZONE) > 선 침범(LINE_CROSS) > 구역 외 주차(OUT_OF_ZONE)
    순으로 하나만 보고한다.
```

Task 2 Step 5에서 넣은 예외 문단 뒤에 한 문장을 덧붙인다.

```python
    EV_OVERSTAY가 최상위인 이유는 판정 근거가 다르기 때문이다 — 나머지는 모두
    "지금 이 프레임의 기하학적 배치"를 보지만 EV_OVERSTAY는 "이 자리를 얼마나
    오래 차지했는가"를 본다. 통행로를 막은 채 2시간 충전구역을 점유했다면
    더 오래 지속된 쪽을 보고하는 게 운영 판단에 맞다.
```

- [ ] **Step 7: `moved` 처리에서 `open_violation` 리셋 제거**

`:869-876`에서 `state.open_violation = ViolationStatus.NONE` 한 줄을 지우고 주석을 보강한다.

```python
                moved = _centroid_distance(state.last_bbox, detection.bbox) > self._movement_epsilon
                if moved:
                    state.stationary_since = detection.captured_at
                    state.last_bbox = detection.bbox
                    # (319 리뷰 재검토, C-1) open_violation은 여기서 리셋하지 않는다.
                    # 미세 이동마다 "이미 발행한 사건"을 잊으면 같은 차·같은 자리에
                    # 대해 같은 이벤트가 반복 발행돼 FR-PARK-010을 위반한다.
                    # 리셋은 아래 홈 구역 변경 시점에 한다.
                state.last_seen_at = detection.captured_at
```

- [ ] **Step 8: 첫 계산 루프에 점유 시계 갱신 추가**

`:882` 부근의 dict 선언에 하나를 추가한다.

```python
        zone_overlaps_by_track: dict[int, list[ZoneOverlap]] = {}
        home_zone_by_track: dict[int, ZoneOverlap | None] = {}
        dwell_by_track: dict[int, float] = {}
        occupancy_by_track: dict[int, float] = {}
        ignored_overlap_by_track: dict[int, ZoneOverlap | None] = {}
```

같은 루프의 `dwell_by_track[detection.track_id] = ...` 바로 뒤에 삽입한다.

```python
            dwell_by_track[detection.track_id] = (detection.captured_at - state.stationary_since).total_seconds()
            # (319 리뷰 재검토, C-1) 홈 구역 점유 시계 갱신. 같은 구역을 계속
            # 점유하는 동안에는 미세 이동과 무관하게 시계를 이어간다.
            home = home_zone_by_track[detection.track_id]
            home_zone_id = home.zone.zone_id if home is not None else None
            if home_zone_id != state.occupied_zone_id:
                state.occupied_zone_id = home_zone_id
                state.zone_occupied_since = detection.captured_at if home_zone_id is not None else None
                # 자리를 옮겼거나 구역을 벗어났으면 이미 발행한 사건도 끝난 것으로
                # 본다 — 여기가 open_violation 리셋의 유일한 지점이다.
                state.open_violation = ViolationStatus.NONE
            occupancy_by_track[detection.track_id] = (
                (detection.captured_at - state.zone_occupied_since).total_seconds()
                if state.zone_occupied_since is not None
                else 0.0
            )
```

- [ ] **Step 9: 호출부에 `occupancy_seconds` 전달**

`:967-975`의 `classify_violation(...)` 호출에 인자를 추가한다.

```python
            status, zone, ratio = classify_violation(
                overlaps,
                dwell_seconds=dwell_seconds,
                min_dwell_seconds=self._min_dwell_seconds,
                blocked_zone=blocked_zone,
                intruded_zone=intruded_zone,
                in_ignored_zone=ignored_overlap_by_track[detection.track_id] is not None,
                deferred_intrusion=deferred_intrusion,
                occupancy_seconds=occupancy_by_track[detection.track_id],
            )
```

- [ ] **Step 10: 신규 테스트 2개 통과 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_ev_overstay_clock_survives_sub_threshold_jitter \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_open_violation_survives_sub_threshold_jitter -v; cd ../..
```

기대: `Ran 2 tests` / `OK`

- [ ] **Step 11: 전체 self-test — 회귀 판정**

```bash
$SELFTEST 2>&1 | tail -30
```

**깨지는 테스트가 나올 수 있다.** `open_violation` 리셋 조건과 EV 우선순위가 바뀌었기 때문이다. 각각에 대해 판단한다.

| 증상 | 판정 | 조치 |
| --- | --- | --- |
| 미세 이동 후 같은 status가 재발행되기를 기대하던 테스트 | **개선** | 기대값을 "재발행 없음"으로 고치고, 왜 바뀌는지 docstring에 한 줄 추가 |
| EV 시간 초과 + AISLE/DOUBLE_PARK 동시 상황에서 AISLE/DOUBLE_PARK를 기대 | **의도된 우선순위 변경** | 기대값을 EV_OVERSTAY로 고치고 근거 명시 |
| 위 둘 중 어느 쪽도 아닌 실패 | **회귀** | 멈추고 원인을 찾는다. 기대값을 고쳐서 넘기지 않는다 |

세 번째가 나오면 진행하지 말고 사람에게 보고한다.

- [ ] **Step 12: 전체 통과 확인**

```bash
$SELFTEST 2>&1 | tail -3
```

기대: `Ran 73 tests` / `OK`

- [ ] **Step 13: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "$(cat <<'EOF'
fix(ai): EV 점유 시계를 정차 시계와 분리 (리뷰 C-1 1/2)

EV_OVERSTAY가 재려는 값은 "이 차가 이 구역을 점유한 시간"인데 코드는
stationary_since("연속 무이동 시간")를 쓰고 있었다. 앵커 대비
movement_epsilon(1280px 폭에서 약 13px)을 넘는 이동 한 번에 시계가 0으로
돌아가, 같은 차·같은 자리인데 EV_OVERSTAY에서 RESTRICTED_ZONE으로 강등
재발행된 뒤 다시 EV_OVERSTAY가 발행됐다(재현 확인). FR-PARK-010 위반이다.

TrackState에 zone_occupied_since를 두고 홈 구역이 바뀔 때만 리셋한다.
open_violation 리셋도 moved가 아니라 홈 구역 변경에 연동했다 — 시계만
분리하면 "이미 발행한 사건"을 잊어버려 중복 발행이 남는다.

EV 시간 초과 판정을 min_dwell_seconds 게이트보다 앞으로 옮겼다. 게이트가
dwell_seconds를 쓰는데 미세 이동이 잦으면 dwell이 영영 게이트를 못 넘어
2시간을 점유해도 OBSERVING에 머문다. 결과적으로 EV_OVERSTAY가 우선순위
최상위가 되며, 판정 근거가 "지금 프레임의 배치"가 아니라 "누적 점유
시간"이라는 점에서 타당하다 — docstring에 명시했다.

트랙 삭제/ID 스위치로 인한 리셋은 다음 커밋에서 다룬다.

319
EOF
)"
```

---

## Task 4: C-1 (2/2) — 위치 기반 재결합

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` — `:657-670`(`ViolationMonitor` docstring), `:732`, `:744-760`, `:836-860`, `:1005-1010`, `:1359`, 기존 테스트 2개

**Interfaces:**
- Consumes: Task 3의 `TrackState.zone_occupied_since` (보관·복원 대상에 포함됨)
- Produces:
  - `ViolationMonitor._reunification_archive: list[TrackState]` (기존 `dict[int, TrackState]`에서 변경)
  - `ViolationMonitor._claim_reunifiable(detection: VehicleBox) -> TrackState | None`
  - `dwell_reunification_seconds` 기본값 `30.0` (기존 `120.0`)

### 배경

`56e3bb8`의 재결합은 `track_id`로만 조회한다. Ultralytics `bytetrack.yaml`의 `track_buffer: 30`이 프레임 수 그대로 쓰이므로(`byte_tracker.py:261`의 `max_frames_lost = args.track_buffer`), 5fps에서 약 6초 뒤에는 추적기가 새 번호를 붙인다. 즉 기본값 120초는 실제로는 2~6초 구간에서만 유효하다.

- [ ] **Step 1: 실패하는 테스트 2개 작성**

Task 3에서 추가한 테스트 뒤에 이어 붙인다.

```python
    def test_ev_overstay_not_reset_by_track_id_change(self) -> None:
        """추적기가 같은 차에 새 track_id를 붙여도 점유 시계가 이어진다
        (319 리뷰 C-1).

        ByteTrack은 track_buffer(기본 30프레임 = 5fps에서 약 6초)를 넘겨 사라진
        트랙을 잊고 재등장 시 새 번호를 발급한다. 번호로만 재결합하면 그
        시점부터 영영 못 잇는다 — 위치로 재식별한다.
        """
        zone = self.make_zone(
            "EV-01", ZoneType.EV_FAST, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)], allowed_minutes=1.0
        )
        registry = ZoneRegistry([zone])
        monitor = ViolationMonitor(
            registry, min_overlap_ratio=0.40, min_dwell_seconds=10.0,
            movement_epsilon=0.01, track_grace_seconds=2.0,
        )
        bbox = BoundingBox(0.05, 0.05, 0.25, 0.25)
        other = BoundingBox(0.60, 0.60, 0.80, 0.80)
        base_time = datetime(2026, 7, 30, 12, 0, 0, tzinfo=timezone.utc)

        def step(seconds: float, track_ids: tuple[int, ...]) -> list[ViolationEvent]:
            dets = []
            for track_id in track_ids:
                dets.append(
                    VehicleBox(
                        track_id=track_id,
                        bbox=bbox if track_id != 99 else other,
                        confidence=0.9,
                        frame_id=int(seconds),
                        captured_at=base_time + timedelta(seconds=seconds),
                    )
                )
            return monitor.update(dets)

        step(0, (1, 99))
        first = step(10, (1, 99))
        self.assertEqual([e.status for e in first if e.track_id == 1], [ViolationStatus.RESTRICTED_ZONE])

        # track 1이 8초간 사라진다 — track_grace_seconds(2초)도 ByteTrack의
        # track_buffer(약 6초)도 넘긴다. 다른 차(99)는 계속 보여 update()는 돈다.
        for seconds in (11, 13, 15, 17):
            step(seconds, (99,))

        # 같은 자리에 새 번호(2)로 재등장
        step(18, (2, 99))
        later = step(61, (2, 99))
        self.assertEqual([e.status for e in later if e.track_id == 2], [ViolationStatus.EV_OVERSTAY])

    def test_track_not_reunified_when_reappearing_elsewhere(self) -> None:
        """다른 자리에서 재등장하면 재결합하지 않는다 — 차량 교체 오탐 방어.

        위치 기반 재결합의 위험은 A가 나간 자리에 B가 들어왔을 때 B가 A의
        점유 시계를 물려받는 것이다. 중심점이 movement_epsilon을 넘게 다르면
        같은 차로 보지 않는다.
        """
        zone = self.make_zone("DIS-01", ZoneType.DISABLED, [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0)])
        registry = ZoneRegistry([zone])
        monitor = ViolationMonitor(
            registry, min_overlap_ratio=0.40, min_dwell_seconds=10.0,
            movement_epsilon=0.01, track_grace_seconds=2.0,
        )
        here = BoundingBox(0.05, 0.05, 0.25, 0.25)
        far = BoundingBox(0.60, 0.60, 0.80, 0.80)
        base_time = datetime(2026, 7, 30, 12, 0, 0, tzinfo=timezone.utc)

        monitor.update([VehicleBox(track_id=1, bbox=here, confidence=0.9, frame_id=0, captured_at=base_time)])
        for seconds in (5, 6):
            monitor.update(
                [VehicleBox(track_id=98, bbox=far, confidence=0.9, frame_id=int(seconds),
                            captured_at=base_time + timedelta(seconds=seconds))]
            )
        self.assertNotIn(1, monitor._tracks)

        # 전혀 다른 자리에서 새 번호로 등장 -> 이어받지 않는다.
        events = monitor.update(
            [VehicleBox(track_id=2, bbox=BoundingBox(0.30, 0.30, 0.50, 0.50), confidence=0.9,
                        frame_id=7, captured_at=base_time + timedelta(seconds=7))]
        )
        self.assertEqual(events, [])
        self.assertEqual(monitor._tracks[2].stationary_since, base_time + timedelta(seconds=7))
```

- [ ] **Step 2: 실패 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_ev_overstay_not_reset_by_track_id_change -v; cd ../..
```

기대: `FAILED` — track 2에서 `EV_OVERSTAY`가 아니라 빈 목록이나 `RESTRICTED_ZONE`

- [ ] **Step 3: 보관함을 리스트로 바꾸고 기본값 조정**

`:732`의 기본값을 바꾼다.

```python
        dwell_reunification_seconds: float = 30.0,
```

`:744-752`의 보관함 선언과 주석을 바꾼다.

```python
        self._tracks: dict[int, TrackState] = {}
        # track_grace_seconds를 넘겨 self._tracks에서 삭제된 트랙을 잠시 보관한다
        # (319 리뷰 재검토, C-1). dwell_reunification_seconds 이내에 같은 자리에
        # 차가 다시 나타나면 여기서 꺼내 정차·점유 시계를 이어간다. 그 창을 넘기면
        # _prune_reunification_archive가 버린다(메모리 누수 방지).
        #
        # track_id를 키로 쓰지 않는 이유는 _claim_reunifiable의 docstring 참고.
        self._reunification_archive: list[TrackState] = []
```

- [ ] **Step 4: `_prune_reunification_archive` 재작성 + `_claim_reunifiable` 신설**

`:752-760`의 `_prune_reunification_archive`를 아래 둘로 교체한다.

```python
    def _prune_reunification_archive(self, now: datetime) -> None:
        self._reunification_archive = [
            state
            for state in self._reunification_archive
            if (now - state.last_seen_at).total_seconds() <= self._dwell_reunification_seconds
        ]

    def _claim_reunifiable(self, detection: VehicleBox) -> TrackState | None:
        """보관함에서 이 탐지와 같은 차로 볼 수 있는 트랙을 찾아 꺼낸다.

        track_id로 찾지 않는 이유: ByteTrack은 track_buffer(bytetrack.yaml 기본
        30프레임, --frame-interval-ms 200이면 약 6초)를 넘겨 사라진 트랙을 잊고,
        재등장 시 새 번호를 발급한다. 번호로 찾으면 그 시점부터 영영 못 잇는다.

        근접 판정에 movement_epsilon을 그대로 쓴다 — 앵커 이동 판정과 같은
        잣대라 "같은 자리"의 정의가 한 곳으로 유지된다.

        보관함 길이는 "방금 사라진 트랙" 수라 한 자릿수다. 선형 스캔이지만
        프레임당 비용은 무시할 수준이고 새 할당도 없다.
        """

        best_index: int | None = None
        best_distance: float | None = None
        for index, archived in enumerate(self._reunification_archive):
            elapsed = (detection.captured_at - archived.last_seen_at).total_seconds()
            if not (0.0 <= elapsed <= self._dwell_reunification_seconds):
                continue
            distance = _centroid_distance(archived.last_bbox, detection.bbox)
            if distance > self._movement_epsilon:
                continue
            if best_distance is None or distance < best_distance:
                best_index, best_distance = index, distance
        if best_index is None:
            return None
        state = self._reunification_archive.pop(best_index)
        state.track_id = detection.track_id  # 추적기가 새 번호를 붙였을 수 있다
        return state
```

- [ ] **Step 5: 신규 트랙 분기에서 `_claim_reunifiable` 사용**

`:838-860`의 `if is_new_track:` 블록을 아래로 바꾼다.

```python
            is_new_track = state is None
            if is_new_track:
                # (319 리뷰 재검토, C-1) track_grace_seconds를 넘겨 삭제된 트랙이라도
                # 같은 자리에 dwell_reunification_seconds 이내로 다시 나타나면
                # "새 트랙"이 아니라 이어진 것으로 본다 — 안 그러면 잠깐의
                # 미탐지/가림 한 번으로 정차·점유 시계가 리셋돼, 수십~백분 단위
                # 누적 시간을 재는 EV_OVERSTAY 같은 판정이 무력화된다(재현 확인됨).
                archived = self._claim_reunifiable(detection)
                if archived is not None:
                    state = archived
                    is_new_track = False
                else:
                    state = TrackState(
                        track_id=detection.track_id,
                        last_bbox=detection.bbox,
                        last_seen_at=detection.captured_at,
                        stationary_since=detection.captured_at,
                    )
                self._tracks[detection.track_id] = state
```

- [ ] **Step 6: purge 지점을 리스트에 맞게 수정**

`:1005-1010`을 바꾼다.

```python
            for track_id in stale_ids:
                # (319 리뷰 재검토, C-1) 바로 버리지 않고 재결합 보관함으로 옮긴다 —
                # dwell_reunification_seconds 이내에 같은 자리에 차가 돌아오면
                # 정차·점유 시계와 open_violation을 이어간다.
                self._reunification_archive.append(self._tracks.pop(track_id))
            self._prune_reunification_archive(now)
```

- [ ] **Step 7: CLI 기본값과 도움말 갱신**

`:1359`를 바꾼다.

```python
    parser.add_argument("--dwell-reunification-seconds", type=float, default=30.0, help="track-grace-seconds를 넘겨 트랙이 삭제된 뒤에도, 같은 자리(중심점이 movement-epsilon 이내)에 이 시간 이내로 차가 다시 나타나면 정차·점유 시각을 이어간다(리뷰 반영, C-1/319). track_id가 아니라 위치로 재식별하므로 ByteTrack이 새 번호를 붙여도 이어진다. 너무 크게 잡으면 앞차가 나가고 뒷차가 같은 자리에 들어온 것을 같은 차로 오인할 수 있다.")
```

- [ ] **Step 8: `ViolationMonitor` docstring 갱신**

`:657-670`의 `dwell_reunification_seconds` 설명 문단에서 "같은 track_id가" → "같은 자리에 차가"로 고치고, 마지막에 한 문장을 더한다.

```
    재식별은 track_id가 아니라 중심점 근접으로 한다 — ByteTrack은
    track_buffer(기본 30프레임)를 넘기면 새 번호를 발급하므로 번호로는 이을
    수 없다.
```

- [ ] **Step 9: 기존 재결합 테스트 2개 갱신**

`_reunification_archive`를 dict로 다루는 곳은 정확히 두 군데다. 리스트 형태로 고친다.

| 테스트 | 현재 | 변경 |
| --- | --- | --- |
| `test_monitor_ev_overstay_survives_brief_occlusion_beyond_track_grace` (`:2185` 부근) | `self.assertIn(1, monitor._reunification_archive)` | `self.assertEqual([s.track_id for s in monitor._reunification_archive], [1])` |
| `test_track_not_reunified_beyond_dwell_reunification_window` (`:2519` 부근) | `self.assertNotIn(1, monitor._reunification_archive)` | `self.assertEqual(monitor._reunification_archive, [])` |

두 테스트의 나머지 부분은 그대로 둔다. 후자는 이미 `dwell_reunification_seconds=30.0`을 명시적으로 넘기고 40초 간격을 쓰므로 새 기본값과 무관하게 유효하다.

`test_track_state_expires_after_grace_period`(`:2507` 부근)는 `_reunification_archive`를 직접 보지 않는다. 다만 `ViolationMonitor`를 기본값으로 만들고 11초 뒤 같은 위치에 재등장시키는데, 새 기본값 30초 안이고 위치도 같으므로 재결합이 유지된다 — **수정 불필요**. 실행해서 통과하는지만 확인한다.

- [ ] **Step 10: 신규 테스트 통과 확인**

```bash
cd ai/tracking && $PY -m unittest \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_ev_overstay_not_reset_by_track_id_change \
    jetson_vehicle_tracking_baseline.BaselineLogicTests.test_track_not_reunified_when_reappearing_elsewhere -v; cd ../..
```

기대: `Ran 2 tests` / `OK`

- [ ] **Step 11: 전체 self-test 통과 확인**

```bash
$SELFTEST 2>&1 | tail -3
```

기대: `Ran 75 tests` / `OK`

실패가 남으면 Task 3 Step 11의 판정 표를 같은 방식으로 적용한다.

- [ ] **Step 12: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "$(cat <<'EOF'
fix(ai): 트랙 재결합을 track_id가 아니라 위치로 판단 (리뷰 C-1 2/2)

56e3bb8의 재결합 보관함은 track_id로만 조회한다. Ultralytics
bytetrack.yaml의 track_buffer(기본 30)가 프레임 수 그대로 쓰이므로
(byte_tracker.py의 max_frames_lost = args.track_buffer), --frame-interval-ms
200이면 약 6초 뒤 추적기가 새 번호를 붙인다. 즉 기본값 120초는 실제로는
2~6초 구간에서만 유효했고, 그보다 긴 가림에서는 여전히 시계가 리셋됐다
(재현 확인).

보관함을 리스트로 바꾸고 중심점이 movement_epsilon 이내인 항목을 찾도록
했다. 앵커 이동 판정과 같은 잣대라 "같은 자리"의 정의가 한 곳으로 모인다.

기본값을 120초에서 30초로 낮췄다. 위치로 잇게 되면 창을 길게 둘 이유가
없고, 짧을수록 앞차가 나간 자리에 뒷차가 들어온 것을 오인할 여지가 준다.
다른 자리에서 재등장하면 이어받지 않는다는 것을 테스트로 고정했다.

319
EOF
)"
```

---

## Task 5: I-7 — 내장 self-test를 pytest에 편입

**Files:**
- Create: `ai/training/tests/test_tracking_self_tests.py`

**Interfaces:**
- Consumes: `jetson_vehicle_tracking_baseline.run_self_tests() -> int` (성공 시 0)
- Produces: 없음

### 배경

리포 루트에 CI 설정이 없고, `ai/training/tests/`의 pytest는 이 파일을 수집하지 않는다. Task 1~4가 테스트를 크게 건드렸는데 자동 실행이 없으면 다음 사람이 깨뜨려도 아무도 모른다. `conftest.py`가 이미 `ai/tracking`을 `sys.path`에 넣고 있어 추가 설정이 필요 없다.

- [ ] **Step 1: 래퍼 작성**

`ai/training/tests/test_tracking_self_tests.py`:

```python
"""Jetson 베이스라인의 내장 self-test를 팀 표준 pytest 실행에 편입한다.

리뷰 반영(I-7/319). jetson_vehicle_tracking_baseline.py는 unittest 모음을
파일 안에 들고 있고 `--self-test`로만 돌릴 수 있었다. 리포에 CI 설정이
없어서, 이 래퍼가 없으면 `pytest ai/training/tests`를 돌려도 위반 판정
로직의 회귀가 잡히지 않는다.

conftest.py가 ai/tracking을 sys.path에 넣으므로 그대로 import된다.
"""

from jetson_vehicle_tracking_baseline import run_self_tests


def test_tracking_self_tests_pass() -> None:
    assert run_self_tests() == 0
```

- [ ] **Step 2: pytest 실행 — 새 테스트가 수집·통과하는지**

```bash
$PY -m pytest ai/training/tests/test_tracking_self_tests.py -v 2>&1 | tail -5
```

기대: `test_tracking_self_tests_pass PASSED` / `1 passed`

- [ ] **Step 3: 전체 pytest 통과 확인**

```bash
$PY -m pytest ai/training/tests -q 2>&1 | tail -5
```

기대: 전부 통과. worktree에는 372번의 `test_replay_annotate_zones.py`가 없으므로 메인 체크아웃(94개)보다 개수가 적다.

- [ ] **Step 4: 커밋**

```bash
git add ai/training/tests/test_tracking_self_tests.py
git commit -m "$(cat <<'EOF'
test(ai): 트래킹 베이스라인 self-test를 pytest로 편입

리뷰 I-7. jetson_vehicle_tracking_baseline.py의 unittest 모음은 --self-test
CLI로만 돌릴 수 있었고 리포에 CI 설정이 없어, 75개 테스트를 자동으로 돌리는
것이 아무것도 없었다. 이번 MR이 판정 로직과 테스트를 크게 건드렸으므로
회귀 감지 경로를 먼저 만들어 둔다.

conftest.py가 이미 ai/tracking을 sys.path에 넣고 있어 3줄로 끝난다.

319
EOF
)"
```

---

## Task 6: 최종 검증과 푸시

**Files:** 없음 (검증만)

- [ ] **Step 1: 완료 기준 1 — self-test 전체**

```bash
$SELFTEST 2>&1 | tail -3
```

기대: `Ran 75 tests` / `OK`

- [ ] **Step 2: 완료 기준 2 — pytest 전체**

```bash
$PY -m pytest ai/training/tests -q 2>&1 | tail -3
```

기대: 전부 통과

- [ ] **Step 3: 완료 기준 3 — 재현 시나리오 재검증**

`/c/Users/SSAFY/AppData/Local/Temp/claude/C--kiddo-ssafy-pjt1/ef6cc455-53bb-4208-8ea7-b6d058ff43ff/scratchpad/recheck_319.py`가 리뷰 재검토에 쓴 재현 스크립트다. 워크트리의 파일을 대상으로 다시 돌린다.

```bash
SCRATCH=/c/Users/SSAFY/AppData/Local/Temp/claude/C--kiddo-ssafy-pjt1/ef6cc455-53bb-4208-8ea7-b6d058ff43ff/scratchpad
cp ai/tracking/jetson_vehicle_tracking_baseline.py "$SCRATCH/head319.py"
cd "$SCRATCH" && $PY recheck_319.py; cd -
```

스크립트가 `ZoneType.EV_CHARGING`을 쓰므로 **먼저 `EV_FAST`로 고쳐야 한다**(`make_monitor` 안 1곳, C 섹션의 JSON 문자열 2곳).

기대:
- 시나리오 A(미세 이동): `RESTRICTED_ZONE` 1건 + `EV_OVERSTAY` 1건으로 끝난다. 수정 전의 `t=85 RESTRICTED_ZONE`, `t=135 EV_OVERSTAY` 재발행이 사라진다.
- 시나리오 B(ID 스위치): track 2가 t=61에 `EV_OVERSTAY`를 받는다. 수정 전의 t=61 `RESTRICTED_ZONE` 중복과 t=75 지연이 사라진다.
- 섹션 C(bool): `거부됨`
- 섹션 D: `plate_number` 유지, `stationary_since`가 t=14로 리셋 — 다른 자리 재등장이므로 정상

- [ ] **Step 4: 완료 기준 4 — `EV_CHARGING` 잔존 확인**

```bash
grep -rn "EV_CHARGING" ai/
```

기대: 2건만. `RESTRICTED_ZONE_TYPES` 위 주석의 설명과 `test_zone_registry_from_file_accepts_all_zone_types`의 거부 케이스.

- [ ] **Step 5: diff 최종 검토**

```bash
git log --oneline origin/feature/ai/319-ev-overstay..HEAD
git diff --stat origin/feature/ai/319-ev-overstay..HEAD
git diff origin/feature/ai/319-ev-overstay..HEAD -- ai/tracking/jetson_vehicle_tracking_baseline.py | head -200
```

확인 항목:
- 커밋 5개 (Task 1~5)
- 변경 파일 2개
- 범위 밖 변경(I-1/I-2/I-5/I-6/I-8/I-9, 파일 분해)이 섞이지 않았는지

- [ ] **Step 6: 푸시 — 사람 확인 후**

**여기서 멈추고 사람에게 보고한다.** 319 브랜치는 리뷰가 걸려 있는 공유 브랜치이고, 푸시는 되돌리기 어려운 작업이다.

승인받은 뒤:

```bash
git push origin HEAD:feature/ai/319-ev-overstay
```

- [ ] **Step 7: worktree 정리**

```bash
cd /c/kiddo/ssafy/pjt1
git worktree remove /c/kiddo/ssafy/pjt1-319-review-fix
git worktree list
```

메인 워킹트리가 여전히 `feature/ai/372-zone-annotator`이고 스테이징된 파일 4개가 그대로인지 확인한다.

```bash
git status --short
```

---

## 완료 후 남는 일 (이 계획 밖)

MR 설명에 아래를 적고 후속 이슈로 올린다.

| 항목 | 왜 이번에 안 하는가 |
| --- | --- |
| **백엔드 V2 마이그레이션** (계약 스펙 §5.2) | 백엔드 작업. **이게 없으면 C-2 방향이 반쪽이다** — 가장 먼저 올린다 |
| **서버 중복 판정 억제** | C-3 결정의 백엔드 측 대응 |
| I-1 / I-5 | `allowed_minutes` 미설정·`min_dwell_seconds` 미만 구역 경고 |
| I-2 / I-9 | `ViolationStatus` → `ParkingEventType` 매핑 + 완전성 테스트 |
| I-6 | 이벤트에 임계값 싣기 — 스키마 변경이라 백엔드 협의 필요 |
| I-8 | `time.monotonic()` 기반 경과 시간 |
| 리뷰 §7 | 파일 분해 |

로컬 문서 갱신(커밋 대상 아님 — `docs/`는 팀이 추적 여부 미정):
- `docs/superpowers/specs/2026-07-22-smart-parking-ai-design.md:136` — 판정 주체를 엣지로 수정
- `docs/superpowers/reviews/2026-07-30-mr-319-ev-overstay-review.md` — 재검토 결과 섹션 추가
