# MR 319 리뷰 후속 수정 설계 (EV_OVERSTAY)

| 항목 | 내용 |
| --- | --- |
| Jira Task | 319 |
| 대상 브랜치 | `feature/ai/319-ev-overstay` (head `56e3bb8`) |
| 작업 브랜치 | `feature/ai/319-ev-overstay-review-fix` → `feature/ai/319-ev-overstay`에 푸시 |
| 근거 문서 | [MR 319 코드리뷰](../reviews/2026-07-30-mr-319-ev-overstay-review.md) |
| 작성일 | 2026-07-30 |
| 변경 대상 | `ai/tracking/jetson_vehicle_tracking_baseline.py`, `ai/training/tests/test_tracking_self_tests.py`(신규) |

> 이 문서의 코드 라인 번호는 모두 **브랜치 head `56e3bb8` 기준**입니다.

---

## 1. 배경

`feature/ai/319-ev-overstay`는 리뷰(2026-07-30 11:00) 이후 커밋 3개(`d0f7b85`, `34ff5fd`, `56e3bb8`)로 지적사항을 반영했다. 재검토 결과 I-4는 완결됐고 I-3은 핵심이 막혔으나, **C-1은 절반만 수정됐고 C-2는 팀이 문서로 정한 방향과 반대로 갔다.** 이 문서는 그 잔여분을 닫는 설계다.

재검토에서 실측으로 확인한 것:

| 확인 | 결과 |
| --- | --- |
| `--self-test` 실행 (head `56e3bb8`) | 67개 전부 통과 |
| C-1 리셋 경로 ①(미세 이동) 재현 | **여전히 재현됨** — §3.1 |
| C-1 리셋 경로 ③(ID 스위치) 재현 | **여전히 재현됨** — §3.1 |
| `allowed_minutes: true`(bool) 파싱 | **통과함**(→ `1.0`) — I-3 잔여 |
| `allowed_minutes: Infinity` 파싱 | 거부됨 (테스트만 없음) |
| ByteTrack lost-track 보관 폭 | `bytetrack.yaml`의 `track_buffer: 30`, `byte_tracker.py:261`이 `max_frames_lost = track_buffer` — 5fps에서 약 6초 |
| 계약 설계 스펙과 C-2 방향 대조 | **정반대** — §2 |
| 인접 브랜치 `feature/ai/372-zone-annotator` | `annotate_zones.py:42-43`, `zone_annotator.py:18`이 `EV_FAST`/`EV_SLOW` 사용 중 |

## 2. 확정한 결정

| # | 결정 | 근거 |
| --- | --- | --- |
| 1 | **C-2를 `EV_FAST`/`EV_SLOW`로 되돌린다** | 계약 설계 스펙 §5.2가 DB를 이 값으로 확장하고 `EV_CHARGING`을 ENUM에서 제거하기로 확정(11:26 작성, `d0f7b85`보다 앞섬). 급속/완속 허용시간 차등(FR-EV-009)은 값을 합치면 표현할 수 없다. 진행 중인 372 브랜치가 실제 코드에서 이 값을 쓴다 |
| 2 | **시간 초과 판정은 엣지에서 수행한다** (C-3) | 이미 동작하는 코드가 있고 파일럿 검증에 바로 쓸 수 있다. 대신 AI 설계 스펙 §6을 고치고, 서버 중복 발행 억제를 백엔드 후속 작업으로 넘긴다 |
| 3 | **C-1은 "점유 시계 분리 + 위치 기반 재결합"으로 간다** | 리셋 경로 ①②③을 모두 닫는다. 구역 단위 타이머(track_id 비의존)는 차량 교체를 놓치면 방금 도착한 차에 위반 통보가 가는 오탐이라 배제 |
| 4 | **`open_violation` 리셋을 홈 구역 변경에 연동한다** | 시계만 분리하면 중복 발행(`FR-PARK-010` 위반)이 남는다. §3.3 |
| 5 | **이번 브랜치 범위는 블로커 + I-7** | I-1/I-2/I-5/I-6/I-8/I-9는 후속 이슈. I-7만 예외 — 테스트를 크게 건드리는데 자동 실행이 없으면 회귀를 아무도 못 잡는다 |
| 6 | **git worktree로 작업한다** | 현재 워킹트리가 `feature/ai/372-zone-annotator`이고 스테이징된 파일 4개가 있다. 건드리지 않는다 |

## 3. C-1 — dwell 리셋

### 3.1 문제

EV_OVERSTAY가 재려는 값은 "이 차가 이 구역을 점유한 시간"인데, 코드는 `stationary_since`("연속 무이동 시간")를 쓴다. 리셋 경로가 셋이다.

| | 리셋 조건 | 현재 상태 |
| --- | --- | --- |
| ① | 중심이 앵커에서 `movement_epsilon`(기본 0.01, 1280px 폭에서 약 13px)을 넘게 벗어남 (`:871`) | **미수정** |
| ② | `track_grace_seconds`(기본 2.0초) 초과 미탐지로 `TrackState` 삭제 (`:1009`) | `_reunification_archive`로 부분 수정 |
| ③ | ByteTrack이 새 `track_id`를 발급 | **미수정** — 보관함이 `track_id`로만 조회 |

②의 수정도 실효 폭이 좁다. `bytetrack.yaml`의 `track_buffer: 30`이 프레임 수 그대로 쓰이므로(`byte_tracker.py:261`) `--frame-interval-ms 200`(5fps)에서 약 6초 뒤에는 추적기가 새 번호를 붙인다. 즉 기본값 `dwell_reunification_seconds=120.0`(`:732`, `:1359`)은 실제로는 **2~6초 구간에서만** 유효하다.

재현 (`allowed_minutes=1.0`, `min_dwell_seconds=10.0`):

```
① 미세 이동
t= 61 ['EV_OVERSTAY']
t= 71 []                    <- 앵커 대비 0.014 이동 1회
t= 85 ['RESTRICTED_ZONE']   <- 같은 차·같은 자리인데 강등 재발행
t=135 ['EV_OVERSTAY']       <- 같은 주차 세션에 중복 발행

③ ID 스위치 (id=1 -> id=2)
t= 10 id=1 ['RESTRICTED_ZONE']
t= 61 id=2 ['RESTRICTED_ZONE']  <- 같은 차에 두 번째 발행
t= 75 id=2 ['EV_OVERSTAY']      <- 61초여야 하는데 14초 지연
```

### 3.2 점유 시계 분리

`TrackState`(`:539`)에 두 필드를 추가한다.

```python
occupied_zone_id: str | None = None
zone_occupied_since: datetime | None = None
```

`update()`의 첫 루프가 이미 홈 구역을 계산하므로(`home_zone_by_track`) 그 자리에서 갱신한다.

```python
home = home_zone_by_track[detection.track_id]
home_zone_id = home.zone.zone_id if home is not None else None
if home_zone_id != state.occupied_zone_id:
    state.occupied_zone_id = home_zone_id
    state.zone_occupied_since = detection.captured_at if home_zone_id is not None else None
```

`classify_violation`(`:411`)에 `occupancy_seconds: float | None = None` 키워드 인자를 추가하고, EV 시간 초과 비교(`:482-490`)만 이 값을 쓴다. `None`이면 `dwell_seconds`로 폴백한다 — 이 함수를 직접 부르는 기존 단위 테스트가 60여 개라 기본값 없이는 전부 손봐야 한다.

`stationary_since`는 손대지 않는다. DOUBLE_PARK/RESTRICTED_ZONE/LINE_CROSS 판정은 지금 의미 그대로다.

**단, `min_dwell_seconds` 게이트는 EV 한정으로 우회한다.** (계획 작성 중 발견해 이 절을 보강했다.) 게이트가 `dwell_seconds`를 쓰는데, 미세 이동이 `min_dwell_seconds`(기본 600초)보다 잦으면 `dwell_seconds`가 영영 게이트를 못 넘는다. 그러면 점유 시계를 분리해도 판정 자체가 `OBSERVING`에서 막혀 2시간을 점유해도 EV_OVERSTAY가 나오지 않는다. 그래서 시간 초과 확정 분기를 게이트보다 앞으로 옮긴다.

부작용으로 **EV_OVERSTAY가 우선순위 최상위가 된다**(AISLE_BLOCK·DOUBLE_PARK보다 앞). 근거는 판정 성격이 다르다는 점이다 — 나머지는 "지금 이 프레임의 기하학적 배치"를 보고, EV_OVERSTAY만 "이 자리를 얼마나 오래 차지했는가"를 본다. 통행로를 막은 채 2시간 충전구역을 점유했다면 더 오래 지속된 쪽을 보고하는 게 운영 판단에 맞다. `classify_violation` docstring의 우선순위 서술을 함께 고친다.

`allowed_minutes`를 `min_dwell_seconds`보다 작게 설정하면 이 분기가 게이트를 실질적으로 무력화하지만, 그건 리뷰 I-1이 이미 지적한 설정 오류이고 이번 범위 밖이다.

### 3.3 `open_violation` 리셋 조건

시계만 분리하면 ①이 절반만 풀린다. 미세 이동 시 `open_violation`도 `NONE`으로 초기화되므로(`:875`), 새 시계로 EV_OVERSTAY가 제때 판정돼도 "이미 발행한 사건"인 걸 잊고 다시 발행한다.

그래서 `open_violation` 리셋을 `moved`가 아니라 **홈 구역 변경**(`occupied_zone_id` 변경)에 연동한다. 이미 발행한 사건은 차가 자리를 옮겨야 끝나는 것이지 13px 흔들렸다고 끝나는 게 아니다. 차가 실제로 다른 자리로 가면 홈 구역이 바뀌므로 그때 리셋된다.

구현상 위치가 중요하다. 현재 `update()`의 첫 루프는 **① `moved` 처리(`:871-875`) → ② 겹침·홈 구역 계산(`:890-894`) → ③ `dwell_by_track` 채우기** 순서다. `open_violation = ViolationStatus.NONE`을 ①에서 떼어내 ②의 홈 구역 변경 분기로 옮긴다. `stationary_since` 리셋은 ①에 그대로 둔다.

**이 변경은 EV 외 위반에도 적용된다** — 미세 이동 후 DOUBLE_PARK 등도 재발행되지 않는다. 방향은 `FR-PARK-010`(동일 차량의 동일 사건은 종료될 때까지 하나로 통합)에 더 맞지만 기존 동작 변경이므로, 기존 67개 테스트를 돌려 깨지는 것이 개선인지 회귀인지 건건이 판단한다.

### 3.4 위치 기반 재결합

`_reunification_archive`(`:749`)를 `dict[int, TrackState]`에서 `list[TrackState]`로 바꾸고, 조회를 "번호 일치"에서 "중심점 근접"으로 바꾼다.

```python
def _claim_reunifiable(self, detection: VehicleBox) -> TrackState | None:
    """보관함에서 이 탐지와 같은 차로 볼 수 있는 트랙을 꺼낸다.

    track_id로 찾지 않는 이유: ByteTrack은 track_buffer(기본 30프레임)를 넘겨
    사라진 트랙을 잊고 재등장 시 새 번호를 붙인다. 번호로 찾으면 5fps 기준
    약 6초 뒤부터는 영영 못 찾는다.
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

- 근접 판정에 `movement_epsilon`을 그대로 쓴다. 앵커 이동 판정과 같은 잣대라 "같은 자리"의 정의가 하나로 유지된다.
- 후보가 여럿이면 가장 가까운 것을 고른다.
- `track_id` 갱신은 필수다 — `ViolationEvent`에 실리는 값이다.
- 보관함 길이는 "방금 사라진 트랙" 수라 한 자릿수다. 선형 스캔 비용은 무시할 수준이고 hot path에 할당이 늘지 않는다.

`dwell_reunification_seconds` 기본값을 **120.0 → 30.0**으로 낮춘다(`:732`, `:1359`). 위치로 잇게 되면 창을 길게 둘 이유가 없고, 짧을수록 "A가 나가고 B가 같은 자리에 들어온 것"을 오인할 여지가 준다. A가 자리를 뜨는 과정은 추적이 살아 있어 `moved`로 정상 정리되므로 30초는 안전한 폭이다.

번호판 대조는 넣지 않는다. 재결합 대상은 새로 생긴 트랙이라 아직 번호판이 없어 실효가 없다.

CLI 도움말(`:1359`)도 "번호가 아니라 위치로 재식별한다"는 점과 새 기본값에 맞게 고친다.

## 4. C-2 — `EV_FAST`/`EV_SLOW` 복원

`d0f7b85`의 통합을 되돌리되, 리뷰 Minor 1(상수화)을 같이 처리한다. EV 타입이 다시 둘이 되므로 이 상수가 실제로 값을 한다.

```python
class ZoneType(str, Enum):          # :105
    GENERAL = "GENERAL"
    DISABLED = "DISABLED"
    EV_FAST = "EV_FAST"
    EV_SLOW = "EV_SLOW"
    AISLE = "AISLE"
    ENTRY_EXIT = "ENTRY_EXIT"

EV_ZONE_TYPES = frozenset({ZoneType.EV_FAST, ZoneType.EV_SLOW})
RESTRICTED_ZONE_TYPES = frozenset({ZoneType.DISABLED}) | EV_ZONE_TYPES   # :123
_SPOT_ZONE_TYPES = frozenset({ZoneType.GENERAL, ZoneType.DISABLED}) | EV_ZONE_TYPES  # :372
```

판정부(`:485`)의 `zone_type is ZoneType.EV_CHARGING`을 `in EV_ZONE_TYPES`로 바꾼다.

`d0f7b85`가 `RESTRICTED_ZONE_TYPES` 위에 남긴 6줄 주석(`:117-122`)은 결론이 뒤집혔으므로 반대 근거로 교체한다 — 계약 설계 스펙 §5.2의 V2 마이그레이션 계획, FR-EV-009의 급속/완속 차등 요구.

**한계**: 리뷰가 요구한 "`GET /api/hw/parking-zones` 응답과 대조하는 테스트"는 그 API가 `Not started`라 이번에 만들 수 없다. 대신 `from_file`이 6종을 모두 파싱하고 `EV_CHARGING`은 거부한다는 테스트로 스키마를 고정한다. 실제 응답 대조는 API 구현 시 후속.

**백엔드 의존**: 이 방향은 계약 스펙 §5.2의 V2 마이그레이션이 있어야 성립한다. MR 설명에 명시하고 별도 이슈로 올린다.

## 5. I-3 / I-4 / I-7 / C-3

**I-3** — `_parse_zone`(`:318`)에서 `float()` 변환 전에 `bool`을 거부한다. `float(True)`가 `1.0`으로 통과하는 것을 실측 확인했다.

```python
if isinstance(allowed_minutes_raw, bool):
    raise BaselineError(f"allowed_minutes에 bool을 쓸 수 없습니다: {item!r}")
```

**I-4** — 로직은 이미 맞다. `classify_violation` docstring의 우선순위 설명에 "겹침 비율이 더 높은 `DISABLED` 구역이 있어도 EV 시간 초과가 우선한다"를 명시한다. 코드를 읽지 않으면 알 수 없는 판단이다.

**I-7** — `ai/training/tests/test_tracking_self_tests.py` 신규.

```python
"""내장 self-test를 팀 표준 pytest 실행에 편입한다(리뷰 반영, I-7/319)."""

from jetson_vehicle_tracking_baseline import run_self_tests


def test_tracking_self_tests_pass() -> None:
    assert run_self_tests() == 0
```

`conftest.py`가 이미 `ai/tracking`을 `sys.path`에 넣고 있어 추가 설정이 필요 없음을 확인했다. `run_self_tests`(`:2840`)는 성공 시 0을 반환한다.

**C-3** — 결정(엣지 판정 유지)을 두 곳에 남긴다.

1. `docs/superpowers/specs/2026-07-22-smart-parking-ai-design.md:136` 수정 — 로컬 파일. `docs/`가 팀이 추적 여부를 안 정한 폴더라 MR에는 들어가지 않는다.
2. `jetson_vehicle_tracking_baseline.py` 모듈 docstring — 이쪽이 실질적인 기록이다. 서버도 같은 판정 수단(`parking_zones.allowed_minutes`, `ParkingEventType.EV_OVERSTAY`, `NotificationType.EV_OVERSTAY`)을 갖고 있으므로 **중복 발행 억제가 백엔드 쪽에 필요하다**는 점을 명시한다.

## 6. 테스트 계획

| 테스트 | 대응 | 내용 |
| --- | --- | --- |
| `test_ev_overstay_clock_survives_sub_threshold_jitter` | C-1 ① | EV_OVERSTAY 발행 후 `movement_epsilon` 초과 이동 1회 → 추가 이벤트 0건 |
| `test_ev_overstay_not_reset_by_track_id_change` | C-1 ③ | 같은 자리에서 `track_id` 1 → 공백 → `track_id` 2 재등장 → 점유 시계 유지 |
| `test_track_not_reunified_when_reappearing_elsewhere` | C-1 오탐 방어 | 다른 자리에서 재등장하면 재결합하지 않는다 |
| `test_open_violation_survives_sub_threshold_jitter` | C-1 §3.3 | 홈 구역이 그대로면 같은 상태를 재발행하지 않는다 |
| `test_ev_overstay_applies_to_ev_slow_zone` | C-2 | 현재 `EV_FAST`만 테스트돼 EV 집합에서 `EV_SLOW`를 빼도 통과한다 |
| `test_zone_registry_from_file_accepts_all_zone_types` | C-2 | 6종 파싱 + `EV_CHARGING` 거부 |
| `test_zone_registry_from_file_rejects_bool_allowed_minutes` | I-3 | `true` → `BaselineError` |
| `test_zone_registry_from_file_rejects_infinite_allowed_minutes` | I-3 | `Infinity` → `BaselineError` |
| `test_tracking_self_tests_pass` | I-7 | pytest 래퍼 |

기존 테스트 수정:

- `EV_CHARGING`을 쓰는 9개 → `EV_FAST`로 복원
- `test_monitor_ev_overstay_survives_brief_occlusion_beyond_track_grace` → 위치 기반 재결합에 맞게 유지·보강
- `test_track_not_reunified_beyond_dwell_reunification_window` → 새 기본값(30초)과 위치 매칭에 맞게 수정
- `test_monitor_ev_overstay_not_masked_by_higher_ratio_overlapping_restricted_zone` → `EV_FAST`로 복원

## 7. 커밋 분할과 브랜치 전략

베이스는 `origin/feature/ai/319-ev-overstay`(`56e3bb8`)다. `develop`이 아니다 — 리뷰 대상 브랜치 위에 쌓아야 MR 하나로 유지된다.

1. `revert(ai)`: C-2 되돌리기 + `EV_ZONE_TYPES` 상수화 (Minor 1)
2. `fix(ai)`: I-3 `bool` 거부 + I-4 docstring + C-3 모듈 docstring
3. `fix(ai)`: C-1 (1/2) — 점유 시계 분리 + `open_violation` 리셋 조건 + EV 게이트 우회
4. `fix(ai)`: C-1 (2/2) — 위치 기반 재결합
5. `test(ai)`: I-7 pytest 래퍼

C-1을 두 커밋으로 나눈 이유는 리뷰어가 한쪽만 반려할 수 있는 독립적인 변경이기 때문이다 — 시계 분리는 판정 로직, 재결합은 트랙 수명 관리다.

319 브랜치는 `origin/develop`보다 22 커밋 뒤에 있으나 시험 머지상 충돌이 없다. 리베이스는 리뷰 재검토 diff를 흐리므로 하지 않고, 머지 직전 판단으로 남긴다.

작업은 git worktree에서 한다. 현재 워킹트리가 `feature/ai/372-zone-annotator`이고 스테이징된 파일 4개(`annotate_zones.py`, `replay/zone_annotator.py`, `zones_pilot.json`, `test_replay_annotate_zones.py`)가 있어 건드리면 안 된다.

## 8. 완료 기준

1. `python ai/tracking/jetson_vehicle_tracking_baseline.py --self-test` 전부 통과
2. `pytest ai/training/tests` 전부 통과
3. 재현 시나리오 ①(미세 이동)·③(ID 스위치)에서 이벤트가 `RESTRICTED_ZONE` 1건 + `EV_OVERSTAY` 1건으로 끝난다
4. `git grep -n "EV_CHARGING"` 결과가 "거부 대상"으로 언급하는 곳(주석·테스트) 외에 없다

## 9. 범위 밖 — 후속 이슈

| 항목 | 내용 |
| --- | --- |
| 백엔드 V2 마이그레이션 | 계약 스펙 §5.2. **이게 없으면 C-2 방향이 반쪽이다** |
| 서버 중복 판정 억제 | C-3 결정의 백엔드 측 대응 |
| I-1 / I-5 | `allowed_minutes` 미설정·`min_dwell_seconds` 미만 구역에 기동 시 경고 |
| I-2 / I-9 | `ViolationStatus` → `ParkingEventType` 매핑 + 완전성 테스트 |
| I-6 | 이벤트에 판정 임계값(`threshold_seconds`) 싣기 — 이벤트 스키마 변경이라 백엔드 협의 필요 |
| I-8 | 벽시계 대신 `time.monotonic()` 기반 경과 시간 |
| 리뷰 §7 | `jetson_vehicle_tracking_baseline.py`(2668줄) 분해 |

## 10. 알려진 한계

- **차량 교체 오인**: A가 나간 직후 30초 안에 B가 정확히 같은 자리(중심 `movement_epsilon` 이내)에 나타나고, A가 빠져나가는 과정이 한 프레임도 안 잡히면 B가 A의 점유 시계를 물려받는다. 확률은 낮지만 0이 아니다. 파일럿 로그로 관찰할 항목이다.
- **6초 초과 가림 + 위치 이동**: 가려진 동안 차가 실제로 움직였다면 재결합되지 않고 시계가 리셋된다. 이건 의도된 동작이다.
- **`occupancy_seconds` 폴백**: `classify_violation`을 직접 부르는 쪽이 이 인자를 빠뜨리면 조용히 `dwell_seconds`로 돌아간다. 리뷰가 싫어하는 "조용한 폴백"이지만, 호출부가 `ViolationMonitor` 하나뿐이고 기존 테스트 60여 개의 호환을 위해 감수한다.
