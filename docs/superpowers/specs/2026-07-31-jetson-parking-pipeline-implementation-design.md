# Jetson 주차 판정 파이프라인 구현 설계 및 티켓 분할

- 작성일: 2026-07-31
- 범위: `hw/jetson/src` 파이프라인 구현 + `ai/tracking` 부품 이관 + 백엔드 사건 계약
- 기준 커밋: `origin/develop` `e303986` (Jira 412 머지)
- 관련 문서: [데이터흐름](../../데이터흐름.md), [구역 폴리곤 계약 설계](./2026-07-30-parking-zone-contract-design.md), [파일럿 영상 리플레이 검증 설계](./2026-07-30-pilot-video-replay-validation-design.md), [MR 319 리뷰 후속 설계](./2026-07-30-mr-319-review-followup-design.md), [AI 파트 설계](./2026-07-22-smart-parking-ai-design.md)

> **줄 번호 기준**: 이 문서의 모든 코드 줄 번호는 기준 커밋 `e303986` 기준이다. 작업 브랜치에 409(테스트 분리) 이전 상태의 baseline이 있으면 줄 번호가 크게 다르다 — `feature/ai/373` 기준으로는 baseline이 2676줄이고 self-test가 파일 안에 인라인으로 남아 있다. 인용 전에 `git show origin/develop:<path>`로 확인할 것.

> **참조 문서 추적 상태**: 위 관련 문서 5개는 모두 `docs/` 아래 **미추적 파일**이다(`git ls-files docs/` → 0건). 클론만 한 팀원에게는 보이지 않으므로 `git log`/`git grep`으로는 찾을 수 없다. §9의 마지막 항목 참고.

## 1. 배경

이 문서는 아키텍처를 제안하지 않는다. 아키텍처는 이미 두 곳에서 확정됐다.

**Jira 412** (`feature/ai/412-tracking-pipeline-foundation`, `adbf6de`, 2026-07-31 10:09)가 `hw/jetson/src` 아래에 모듈 골격과 타입 계약을 커밋했다. 내용이 있는 것은 계약뿐이다:

| 파일 | 내용 |
|---|---|
| `parking/models.py` | 식별자 `NewType` 4종, 상태 enum 5종(`PresenceSignal`, `ZoneVisitState`, `ParkingState`, `IncidentState`, `IncidentTransitionType`), frozen dataclass 7종 |
| `tracking/models.py` | `TrackSegmentId`/`PhysicalVehicleId`/`ParkingSessionId`/`VehicleId`, `MotionSignal`, `BoundingBox`, `TrackObservation`, `VehicleContext`, `PhysicalVehicleSnapshot` |
| `parking/zone_visit_tracker.py` | `Protocol` + 상태 전이 정책 docstring |
| `parking/parking_episode_tracker.py` | `Protocol` + 600초 정책 docstring |
| `parking/incident_reducer.py` | `Protocol` + 중복 억제 정책 docstring |

나머지 20여 개 파일(`tracking/{entity_resolver,motion_estimator,context_matcher,pipeline,protocols,geometry}`, `tracking/adapters/ultralytics_bytetrack`, `parking/{assignment_resolver,zone_registry,geometry,pipeline}`, `parking/rules/{restricted_zone,ev_overstay,bad_parking,double_parking,models}`, `communication/{backend_client,models,outbox}`, `camera/{frame_source,models}`, `application/monitoring_pipeline`)은 docstring 한 줄짜리 자리표시자다. **구현 0줄, 테스트 0개** (`hw/jetson/tests/`에 `.gitkeep`만).

**`docs/데이터흐름.md`**가 모듈 간 계약과 책임 경계를 확정했다. 계층별 입력·출력·"하지 않는 일"과 여섯 문장의 공통 규칙이 그것이다.

이 문서가 하는 일은 셋이다.

1. 두 문서가 비워 둔 설계 결정 7개를 확정한다 (§4)
2. 실행 전략을 정한다 (§5)
3. 4인 병렬 기준으로 티켓을 쪼갠다 (§6)

## 2. 확정된 계약 — 재논의하지 않음

아래는 412 코드와 `데이터흐름.md`가 이미 정한 것이다. 구현 중 이견이 생기면 이 문서가 아니라 해당 문서를 고쳐야 한다.

| 항목 | 확정 내용 |
|---|---|
| 상태축 분리 | `ZoneVisit`(구역 방문)과 `ParkingEpisode`(600초 정지)는 서로 독립. 한 차량이 여러 구역을 동시 방문 가능 |
| 식별자 분리 | `TrackSegmentId`(ByteTrack, 일시적) / `PhysicalVehicleId`(젯슨 내부) / `ParkingSessionId`·`VehicleId`(백엔드) |
| 600초 소유자 | `ParkingEpisodeTracker` 한 곳. 다른 어떤 판정도 이 값을 쓰지 않는다 |
| `UNKNOWN` 처리 | `MotionSignal.UNKNOWN`·`PresenceSignal.UNKNOWN`은 시간을 누적하지도, 기존 상태를 즉시 초기화하지도 않는다 |
| 사건 3단계 | `CANDIDATE`(내부) → `EDGE_CONFIRMED` → `RESOLVED`. `CANDIDATE`는 outbox에 넣지 않는다 |
| 전송 전이 | `OPEN`/`RESOLVE` 2종 + `revision` |
| 규칙 계약 | 규칙은 상태를 보관하지 않는 순수 판정기. `IncidentSignal`만 반환하고 `matched=false`도 반환해야 `RESOLVE`가 만들어진다 |
| 규칙 ↔ 코드 매핑 | `restricted_zone` → `DISABLED_ZONE_UNAUTHORIZED`+`EV_ZONE_UNAUTHORIZED` / `ev_overstay` → `EV_OVERSTAY` / `bad_parking` → `BAD_PARKING`+`OUT_OF_ZONE`+`AISLE_BLOCK` / `double_parking` → `DOUBLE_PARKING` |
| 자격 미확정 | `is_electric`/`is_disabled_vehicle`가 `None`이면 `confirmable=false`. 정보 없음을 무자격으로 간주하지 않는다 |
| 전용구역 진입 정책 | `ZoneVisit`이 `INSIDE`로 확정되면 판정. 10분 주차 완료를 기다리지 않는다 |
| EV 장기 점유 | `ZoneVisit` 점유 시간 기준. `ParkingEpisode`와 무관 |
| 불량 주차 계열 | `PARKED` 이후에만 `confirmable=true` |
| 이중주차 | 출차 경로 정보가 없으면 미구현 유지. 피해 차량을 임의로 만들지 않는다 |
| 임계값 관리 | `config` 한 곳. 코드에 하드코딩 금지 |
| 입차 흐름 | RPi → 백엔드 `POST /hw/parking/entry` → RPi → 젯슨 `POST /internal/entry-events` (383에서 확정). 젯슨은 수신만 한다 |
| `gate_tracking_id` | RPi가 입차 건마다 발급하는 UUID. ByteTrack `track_id`와 다른 이름을 쓴다 (383) |
| 의존 방향 | `camera`/`tracking`/`parking`/`communication`은 서로 직접 호출하지 않는다. `application`만 조립하고 도메인 판단은 하지 않는다 |

**부수 효과 하나를 기록해 둔다.** 현행 baseline의 가장 큰 병리는 `min_dwell_seconds=600`(`ai/tracking/jetson_vehicle_tracking_baseline.py:950`)이 세 가지 판단에 동시 사용되는 것이다 — 주차 확정, 위반 게이트(`:559`, `:641`), 구역 소유자 선정(`:1276-1282`, dwell 비교는 `:1278`). 그 결과 소유자가 정해지지 않은 구역의 침범 판정이 무기한 보류될 수 있다(`:1284-1296`, 코드 주석이 이 트레이드오프를 직접 인정한다).

이 병리는 새 구조에서 재발할 자리가 없다. 소유자 선정이 `assignment_resolver`(겹침 비율 + `AMBIGUOUS` 마진)로 분리되고 dwell 게이트를 쓰지 않으며, 600초는 `ParkingEpisodeTracker` 한 곳에만 남기 때문이다.

단서 하나: baseline은 319(EV_OVERSTAY) 머지 이후 **EV 분기만 `min_dwell_seconds` 게이트를 우회한다**(`:595-641`). 즉 삼중 사용은 EV 규칙에 대해서는 이미 부분적으로 해소돼 있고, 그 우회가 우선순위와 상호작용하는 문제가 코드 주석에 별도로 기록돼 있다. 새 구조는 이를 규칙별 독립 평가로 일반화하는 것이지 없던 것을 만드는 것이 아니다.

## 3. 범위

**포함**

1. `hw/jetson/src` 자리표시자 구현
2. `ai/tracking`의 검증된 부품 이관 (기하 계산, 구역 파서, 캘리브레이션 지문, 프레임 소스, 입차 수신)
3. 백엔드 사건 계약 확정 및 구현
4. 리플레이 검증 재조준 및 임계값 산출

**제외**

- 관리자 웹 폴리곤 에디터 — [구역 계약 설계](./2026-07-30-parking-zone-contract-design.md) §2와 동일한 이유
- 카메라 물리 이동 감지 — 같은 문서 §12 한계 1
- 출차 경로(egress corridor) 구역 데이터 — §7 후속
- 백엔드 알림 정책(동시 성립 사건을 하나로 묶을지) — 백엔드 소관

## 4. 남은 설계 결정

### 4.1 `ai/tracking` baseline과의 관계

**결정: `hw/jetson`이 정본이다. baseline의 검증된 부품은 이관하고, 판정 로직(`ViolationMonitor`, `classify_violation`, `TrackState`)은 폐기한다.**

근거는 `데이터흐름.md`의 `camera` 책임에 "영상 파일 또는 리플레이 소스"와 "fisheye 왜곡 보정"이 명시된 것이다. 이는 baseline의 `VideoFileFrameSource`/`RemapFrameSource`가 하는 일이므로, 문서는 그 부품이 `hw/jetson`으로 옮겨오는 전제로 쓰였다.

판정 로직을 이관하지 않는 이유는 구조 불일치다. baseline은 트랙별 단일 `open_violation` enum(`:693`, `class TrackState`는 `:685`)에 상태를 담고 `classify_violation`(`:484`)이 우선순위로 하나만 반환한다. 새 계약은 규칙별 독립 `IncidentSignal`과 다중 사건 동시 유지를 요구한다. 옮겨서 맞추는 비용이 새로 쓰는 비용보다 크다.

이관 대상과 폐기 대상:

| baseline 자산 | 처리 | 목적지 |
|---|---|---|
| `VideoFileFrameSource`, `RemapFrameSource`, `CapturedFrame` | 이관 | `camera/frame_source.py`, `camera/models.py` |
| `NormalizedPolygon`, `overlap_ratio`, `zone_coverage_ratio` | 이관 | `parking/geometry.py` |
| `ParkingZone`, `ZoneRegistry`, `_parse_zone` | 이관 | `parking/zone_registry.py` |
| `calibration_fingerprint`, `normalize_fingerprint`, `verify_zone_calibration` (371) | 이관 | `camera/` 또는 `parking/zone_registry.py` |
| `entry_event_intake.py` (383) | 이관 + 재배선 | `tracking/context_matcher.py` + `api/` 라우터 |
| `replay/{video_source,overlay,jsonl_publisher,zone_annotator}`, `replay_pilot_video.py`, `annotate_zones.py` | 재조준 | 새 파이프라인을 구동하도록 |
| `ViolationMonitor`, `classify_violation`, `TrackState`, `ViolationStatus`, `ViolationEvent` | 폐기 | — |
| `http_result_publisher.py` | 폐기 | `communication/backend_client.py`가 대체 |

**테스트 92개의 처리를 이관 티켓의 완료 조건에 넣는다.** 409(`refactor/ai/409-split-baseline-tests`)가 self-test를 baseline에서 전부 뽑아내 `ai/training/tests/test_tracking_baseline.py`(2315줄, `def test_` 92개)로 분리해 뒀다. 기준 커밋의 baseline 안에는 테스트가 남아 있지 않다.

이관 티켓은 옮긴 부품에 해당하는 테스트를 `hw/jetson/tests`로 함께 옮겨야 한다. 판정 로직(`ViolationMonitor`/`classify_violation`) 테스트는 폐기 대상이므로 옮기지 않는다. **어느 테스트가 이관 대상이고 어느 것이 폐기 대상인지 분류하는 것 자체를 T-04·T-06의 작업 항목으로 명시한다** — 92개가 한 파일에 있어 부품 테스트와 판정 테스트가 섞여 있고, 분류를 건너뛰면 이관 후 어떤 회귀가 사라졌는지 아무도 모른다.

baseline 파일 삭제는 마지막 티켓이다. 그전까지 두 구현이 병존하지만, `hw/jetson`이 정본이라는 점이 명시돼 있으므로 판정 로직을 baseline 쪽에 추가하는 것은 금지한다.

### 4.2 모델 계약 갭

**결정: `데이터흐름.md`가 정의했으나 코드에 없는 dataclass 7종을 먼저 채운다. 모든 구현 티켓의 선행이다.**

| 타입 | 목적지 | 비고 |
|---|---|---|
| `CapturedFrame` | `camera/models.py` | `camera_id`, `calibration_id`, `width`, `height` 포함 |
| `TrackingBatch` | `tracking/models.py` | `ended_vehicle_ids`, `source_available` 포함 |
| `ParkingPipelineResult` | `parking/models.py` | — |
| `RuleContext` | `parking/rules/models.py` | — |
| `SensorObservation` | `sensors/models.py` (신설) | — |
| `ActuatorCommand` | `actuators/models.py` (신설) | — |
| `EntryContext` | `communication/models.py` | 383의 payload 형식과 일치시킨다 |

추가로 `PhysicalVehicleSnapshot`에 `camera_id`가 없다. `CapturedFrame`에는 있으므로 추적 계층을 지나며 유실된다. 다중 카메라는 [구역 계약 설계](./2026-07-30-parking-zone-contract-design.md) §12 한계 4대로 검증 범위 밖이지만, 필드 하나를 지금 넣는 비용이 나중에 넣는 비용보다 낮다.

### 4.3 `IncidentKey`의 `physical_vehicle_id`

**결정: `IncidentKey`에서 `physical_vehicle_id`를 제거한다. `parking_episode_id`와 `zone_visit_id`가 이미 차량을 함의한다.**

현재 정의(`parking/models.py`)는 `physical_vehicle_id`를 필수 필드로 두고 `parking_episode_id`/`zone_visit_id`를 선택 필드로 둔다. 두 문제가 있다.

에피소드·방문 스코프 키에서는 중복이다. `ParkingEpisode`와 `ZoneVisit`이 애초에 `physical_vehicle_id`로 만들어지므로, 키에 다시 넣으면 같은 정보가 두 곳에 있고 둘이 어긋날 여지가 생긴다.

그리고 재식별이 같은 차에 다른 `PhysicalVehicleId`를 부여하면 같은 상황이 두 사건으로 갈린다. 필드를 빼도 근본 원인은 남는다 — `ParkingEpisode` 자체가 새로 발급되기 때문이다. 그래서 이건 §7 한계로 문서화하고, 완화는 `EntityResolver`가 담당한다.

이 결정은 412가 커밋한 코드를 수정하므로 §6의 T-02에 포함하고, 412 작성자와 확인이 필요한 항목으로 표시한다.

### 4.4 신원 미확정 사건의 전송

**결정: 자격 무관 규칙은 신원 없이도 `EDGE_CONFIRMED`로 만든다. 단 백엔드 스키마가 준비되기 전까지는 outbox에 적재하되 전송하지 않고 로컬 JSONL로만 기록한다.**

`데이터흐름.md`가 이미 규칙별 차등을 정해 놨다. 자격 의존 규칙(`restricted_zone`, `ev_overstay`)은 자격이 `None`이면 `confirmable=false`이고, 자격 무관 규칙(`bad_parking` 계열)은 자격을 입력으로 받지 않으므로 신원 없이도 성립한다.

막고 있는 것은 백엔드다. `parking_events.vehicle_id`가 `NOT NULL`이라 미확정 차량 사건을 저장할 방법이 없다. 이는 `ai/tracking/http_result_publisher.py:19-22`가 "팀 확인 필요"로 남긴 항목이고, 현행 publisher는 `plate_number is None`이면 전송을 건너뛴다(`:95-103`).

AI 설계 §2.2는 원래 서버가 이를 `UNREGISTERED`와 구분되는 `PLATE_UNMATCHED`로 처리하기로 정했다(baseline `:937`). 따라서 백엔드 스키마 완화는 새 요구가 아니라 원래 설계의 미구현분이며, T-03에 포함한다.

전송 보류를 "건너뛰기"가 아니라 "로컬 기록"으로 하는 이유는 파일럿에서 미확정 사건이 얼마나 발생하는지 세야 하기 때문이다. 건너뛰면 그 수를 알 수 없다.

### 4.5 테스트 인프라

**결정: `hw/jetson/tests`에 pytest를 세우고 `requirements-dev.txt`를 신설한다. 순수 상태 머신 3종은 TDD로 구현한다.**

현재 `hw/jetson/requirements.txt`에는 `fastapi`, `uvicorn[standard]`, `pydantic-settings` 3개뿐이고 pytest가 없다. `hw/jetson/tests/`는 비어 있다. 반면 AI 테스트는 `ai/training/tests/`에서 pytest로 돌고, `hw/raspberry-pi/tests/`는 이미 pytest 구조를 갖고 있으므로 그 관례를 따른다.

`ZoneVisitTracker`, `ParkingEpisodeTracker`, `IncidentReducer`는 시각을 인자로 받는 순수 상태 머신이다. 카메라·모델·네트워크 없이 전부 테스트 가능하고, §8의 회귀 시나리오 대부분이 이 세 모듈에서 검증된다. 테스트 인프라가 이 세 티켓의 선행이다.

### 4.6 구역 동기화

**결정: [구역 계약 설계](./2026-07-30-parking-zone-contract-design.md) §6·§8을 `parking/zone_registry.py`로 이관한다. 371이 구현한 부분은 코드를 옮기고, 미구현인 서버 GET·캐시 경로는 새로 만든다.**

같은 문서 §13이 남긴 구현 순서 6번(서버 GET·캐시 경로 + 신설 CLI 인자)이 이 티켓이다. 다만 목적지가 `ai/tracking`이 아니라 `hw/jetson`으로 바뀌고, CLI 인자는 `config`(pydantic-settings)의 환경변수로 바뀐다.

우선순위와 폴백 규칙(§8 표 6행), 지문 불일치 시 기동 거부(§7.3)는 그대로 유지한다.

### 4.7 진입 확인시간 기본값

**결정: `zone_entry_confirm_seconds`를 `config`에 필수 설정값으로 노출하고, 실측 기본값은 파일럿 영상 리플레이로 산출한다.**

"필수 설정값"은 코드에 기본값을 두지 않고 환경변수·`.env`로 반드시 주입받는다는 뜻이다. T-07이 규칙을 구현할 때는 테스트용 값을 주입해 쓰고, 실측값은 T-18이 `.env.example`에 채운다. 이렇게 나누면 측정되지 않은 값이 기본값으로 굳어 조용히 배포되는 일이 없다.

§2에서 확정한 "전용구역 진입은 10분을 기다리지 않는다" 정책의 오탐 위험이 이 값 하나에 걸려 있다. 인접 주차면에 후진 주차하는 차량이 전용구역을 수 초에서 십수 초 덮는 것은 흔하고, 확인시간이 짧으면 그대로 위반이 된다.

산출 절차는 [리플레이 검증 설계](./2026-07-30-pilot-video-replay-validation-design.md)의 경로를 쓴다. 파일럿 영상에서 전용구역 근처 통과·후진 기동 구간을 라벨링하고, 확인시간을 바꿔 가며 오탐 수를 측정해 결정한다. 이 측정 없이 구현을 완료로 표시하지 않는다.

`movement_epsilon`도 같은 성격이다. 현행 `0.01`(정규화 좌표)은 baseline이 임시값으로 둔 것이고, [MR 319 후속 설계](./2026-07-30-mr-319-review-followup-design.md)가 1280px 폭에서 약 13px에 해당한다고 계산해 뒀다. 같은 리플레이 측정에 포함한다.

## 5. 실행 전략 — 수직 관통 후 병렬 확장

계약만 있고 구현이 0인 상태에서 4명이 각자 모듈을 채우면, 통합 시점까지 아무도 파이프라인이 도는 것을 보지 못한다. 그래서 계층별 병렬 분할이 아니라 얇은 수직 관통을 먼저 만든다.

**1단계 — 관통.** `camera` → `tracking`(재식별 없이 `TrackSegmentId`를 `PhysicalVehicleId`로 직결) → `ZoneVisitTracker` → `restricted_zone` → `IncidentReducer` → outbox(JSONL) → `application`. 규칙 하나, 상태축 하나만으로 프레임이 사건까지 도달하는 경로를 완성한다. 나머지 인원은 그동안 테스트 인프라·모델 갭·백엔드 계약을 처리한다.

**2단계 — 확장.** 관통이 되면 남은 상태축(`ParkingEpisodeTracker`, `assignment_resolver`)과 규칙(`ev_overstay`, `bad_parking`), `EntityResolver`, 실제 HTTP outbox, 구역 동기화를 병렬로 붙인다. 각 티켓은 이미 도는 파이프라인에 부품을 끼우는 형태라 통합 비용이 낮다.

**3단계 — 검증·튜닝.** 리플레이로 결정론과 오탐을 검증하고 §4.7의 임계값을 산출한다.

이 순서의 부수 효과로 `EntityResolver`가 격리된다. 재식별 없이도 파이프라인이 돌기 때문에, 재식별 구현이 지연되어도 다른 티켓이 막히지 않는다. [MR 319 후속 설계](./2026-07-30-mr-319-review-followup-design.md)가 측정한 대로 ByteTrack 재결합 유효 폭이 5fps에서 약 2~6초에 불과해 이 부품은 일정 리스크가 가장 크다.

## 6. 티켓 분할

브랜치·MR 규칙은 기존 관례를 따른다 — 1 Jira Task = 1 브랜치 = 1 MR, `feature/ai/<번호>-<slug>`. 아래 `T-nn`은 문서 내 참조용이며 실제 Jira 번호는 발급 시 대응시킨다.

`데모` 열은 데모 최소 경로 포함 여부다. 일정이 확정되면 이 열이 `아니오`인 티켓부터 잘라낸다.

### 1단계 — 기반 및 관통

| ID | 제목 | 파트 | 선행 | 크기 | 데모 |
|---|---|---|---|---|---|
| T-01 | `hw/jetson` pytest 인프라 + `requirements-dev.txt` | AI | — | S | 예 |
| T-02 | 모델 계약 갭 7종 추가 + `camera_id` 전파 + `IncidentKey` 정정 (§4.2, §4.3) | AI | — | M | 예 |
| T-03 | 백엔드 사건 계약 확정 — enum 정렬, 멱등 upsert `OPEN`/`RESOLVE`, `vehicle_id` nullable + `PLATE_UNMATCHED` (§4.4) | BE | — | M | 예 |
| T-04 | `camera` 계층 이관 — `VideoFileFrameSource`, `RemapFrameSource`, 캘리브레이션 지문 (§4.1) | AI | T-01, T-02 | M | 예 |
| T-05 | `tracking` 최소 구현 — `protocols`, `ultralytics_bytetrack` 어댑터, `motion_estimator`, `pipeline`. `EntityResolver`는 통과 구현 | AI | T-02, T-04 | L | 예 |
| T-06 | `parking/geometry` + `zone_registry` 이관 (파일 기반만) + `ZoneVisitTracker` 구현 | AI | T-01 | L | 예 |
| T-07 | `restricted_zone` 규칙 + `IncidentReducer` 구현 | AI | T-02, T-06 | M | 예 |
| T-08 | outbox(JSONL) + `application/monitoring_pipeline` 조립 → **관통 완료** | AI | T-05, T-07 | M | 예 |

T-03은 백엔드 팀과의 합의가 선행이라 착수 시점이 우리 통제 밖이다. 그래서 1단계에 두되 다른 티켓의 선행으로 걸지 않았다. 합의가 늦어지면 T-15가 밀리고 나머지는 진행된다.

### 2단계 — 병렬 확장

| ID | 제목 | 파트 | 선행 | 크기 | 데모 |
|---|---|---|---|---|---|
| T-09 | `ParkingEpisodeTracker` 구현 — 600초, `UNKNOWN` 규칙, 재정지 시 새 `episode_id` | AI | T-08 | M | 예 |
| T-10 | `assignment_resolver` 구현 — 대표 주차면 배정, `AMBIGUOUS` 마진 | AI | T-08 | M | 예 |
| T-11 | `ev_overstay` 규칙 — `ZoneVisit` 점유 시간, `allowed_minutes` 미설정 시 미확정 | AI | T-08 | S | 예 |
| T-12 | `bad_parking` 규칙 — `BAD_PARKING`, `OUT_OF_ZONE`, `AISLE_BLOCK` | AI | T-09, T-10 | L | 예 |
| T-13 | `EntityResolver` 실제 구현 — 트랙 구간 재결합 | AI | T-08 | L | 조건부 |
| T-14 | `zone_registry` 서버 GET + 캐시 + 지문 검증 (§4.6) | AI | T-03, T-06 | M | 아니오 |
| T-15 | `communication/backend_client` 실제 HTTP + 멱등 upsert + outbox 재전송 | AI | T-03, T-08 | L | 예 |
| T-16 | `context_matcher` + `POST /internal/entry-events` 라우터 배선 (383 미해결분) | AI | T-05 | M | 예 |

T-13의 `조건부`는 이런 뜻이다. 재식별 없이도 파이프라인은 돌지만, 데모 영상에서 트랙 ID 스위치가 관측되어 10분 주차 확정이 실패하면 즉시 데모 필수로 승격된다. 판단 근거는 T-17의 리플레이 측정이다.

### 3단계 — 검증·튜닝

| ID | 제목 | 파트 | 선행 | 크기 | 데모 |
|---|---|---|---|---|---|
| T-17 | 리플레이 검증 재조준 — 새 파이프라인 구동 + 결정론 테스트 | AI | T-08 | M | 예 |
| T-18 | 임계값 산출 — `zone_entry_confirm_seconds`, `movement_epsilon` (§4.7) | AI | T-17, T-07 | M | 예 |
| T-19 | 필수 회귀 시나리오 구현 (§8) | AI | T-09, T-12 | M | 예 |

### 4단계 — 후속

| ID | 제목 | 파트 | 선행 | 크기 | 데모 |
|---|---|---|---|---|---|
| T-20 | 출차 경로 구역 데이터 + `double_parking` 규칙 (§7) | AI+BE | T-12 | L | 아니오 |
| T-21 | `sensors` 계층 — 초음파 관측을 보조 증거로 | AI/HW | T-08 | M | 아니오 |
| T-22 | `actuators` 계층 — LED·스피커 경고 + 중복 명령 억제 | AI/HW | T-08 | M | 아니오 |
| T-23 | baseline 폐기 — `jetson_vehicle_tracking_baseline.py` 및 관련 테스트 삭제 | AI | T-12, T-17 | S | 아니오 |

### 인원별 배분 참고

T-02는 `camera`·`tracking`·`rules` 쪽 티켓 전부의 선행이지만 `parking` 상태축 쪽은 아니다. `ZoneVisitTracker`가 쓰는 타입은 412가 이미 커밋했고, `geometry`/`zone_registry` 이관도 신규 dataclass와 무관하다. 그래서 T-02 이후 1단계는 두 갈래 체인으로 갈라진다.

```
T-01 ─┬─ T-06 ── T-07 ─┐
      │                ├─ T-08
      └─ T-02 ── T-04 ── T-05 ─┘
```

**2인 배분.** 갈래가 정확히 둘이라 배분이 단순하다.

| | 담당 | 순서 |
|---|---|---|
| A | 관통 축 | T-02 → T-04 → T-05 |
| B | 판정 축 | T-01 → T-06 → T-07 |
| 공동 | 합류 | T-08 (A·B 양쪽 완료 후) |

B가 T-01(S)을 먼저 끝내야 A의 T-02 테스트도 돌아간다. 그래서 B가 먼저 T-01에 착수하고 A는 그동안 T-02의 타입 정의를 시작한다. 이후 두 체인은 T-08까지 서로를 기다리지 않는다.

2단계에서는 T-09·T-10·T-11·T-15·T-16이 서로 독립이라 두 사람이 각각 둘씩 집어가면 되고, T-12만 T-09·T-10을 기다린다.

**4인 배분.** T-02에 두 명을 붙여 빨리 끝내고, 나머지 두 명이 T-01과 T-03을 각각 잡은 뒤 위 두 체인으로 흩어진다. T-03은 백엔드 합의 대기 구간이 있어 담당자가 그 사이 T-06을 시작할 여유가 생긴다.

**T-03은 인원 배분 밖이다.** 백엔드 파트 작업이고 팀 간 합의가 선행이다. 인원이 적을수록 이 티켓의 대기가 T-15(데모 필수)를 직접 밀기 때문에, 착수 첫날 백엔드 팀에 계약 초안을 전달하는 것을 1단계 시작 조건에 포함한다.

2단계는 T-09·T-10·T-11·T-13·T-15·T-16이 서로 독립이라 4인 병렬이 그대로 가능하다. T-12만 T-09·T-10을 기다린다.

## 7. 알려진 한계

1. **재식별 실패는 사건 분리를 낳는다.** §4.3에서 `IncidentKey`의 중복 필드를 제거해도, `PhysicalVehicleId`가 갈리면 `ParkingEpisode`가 새로 발급되어 같은 상황이 두 사건으로 보고된다. 완화는 T-13이 담당하며, ByteTrack 재결합 유효 폭이 5fps에서 약 2~6초라는 측정([MR 319 후속 설계](./2026-07-30-mr-319-review-followup-design.md))이 이 한계의 크기를 규정한다.

2. **전용구역 진입 즉시 판정은 후진 주차 오탐에 취약하다.** §2의 확정 정책이며 완화 수단은 `zone_entry_confirm_seconds` 하나뿐이다. T-18의 측정 결과가 나쁘면 정책 자체를 재검토해야 한다 — 진입은 낮은 등급 알림, 위반 확정은 주차 후로 나누는 2단 방식이 대안이다.

3. **이중주차는 데모 범위 밖이다.** 출차 경로 구역 데이터가 없으면 확정할 수 없고, `bad_parking`/`AISLE_BLOCK`이 상황 일부를 흡수한다. T-20까지 `double_parking.py`는 항상 `matched=false`를 반환한다.

4. **입차 매칭 실패를 RPi에 알릴 수단이 없다.** 383이 남긴 미해결분이다 — `entry_match_window_seconds`(기본 10초) 안에 매칭하지 못하면 이벤트를 조용히 버리고 재시도도 하지 않는다. T-16은 이 문제를 고치지 않고 라우터 배선만 한다. 파일럿에서 실패 빈도를 보고 창을 넓힐지, 실패 콜백을 추가할지 결정한다.

5. **카메라 1대 전제.** `camera_id`를 계약에 넣지만(§4.2) 실제 검증은 1대로만 한다. [구역 계약 설계](./2026-07-30-parking-zone-contract-design.md) §12 한계 4와 동일.

6. **카메라 물리 이동은 감지하지 못한다.** 지문은 보정 설정 변경만 잡는다. 같은 문서 §12 한계 1과 동일하며 이 문서가 개선하지 않는다.

## 8. 필수 회귀 시나리오

T-19의 완료 조건이다. 대부분 순수 상태 머신 테스트로 작성되며 카메라·모델을 요구하지 않는다.

| # | 시나리오 | 기대 | 검증 모듈 |
|---|---|---|---|
| 1 | 9분 59초 정지 후 관측 종료 | 불량 주차 사건 미발행 | `ParkingEpisodeTracker` |
| 2 | 정확히 600초 정지 | 사건 1회만 발행, 이후 반복 입력에도 중복 없음 | `ParkingEpisodeTracker` + `IncidentReducer` |
| 3 | 5분 정지 후 이동, 다시 정지 | 타이머 초기화, 새 `episode_id` 발급 | `ParkingEpisodeTracker` |
| 4 | 무자격 차량 전용구역 진입 | 진입 확인시간 충족 시 발행, 600초 대기 없음 | `ZoneVisitTracker` + `restricted_zone` |
| 5 | 자격 정보 `None`인 차량의 전용구역 진입 | `confirmable=false`, 미발행 | `restricted_zone` |
| 6 | 탐지 순서를 뒤섞은 동일 프레임 입력 | 결과 동일 | `parking/pipeline` |
| 7 | 관측 공백(`UNKNOWN`) 삽입 | 공백 구간이 600초에 합산되지 않고 상태도 초기화되지 않음 | `ParkingEpisodeTracker` |
| 8 | 인접 주차면 후진 주차로 전용구역 일시 침범 | 진입 확인시간 미달로 미발행 | `ZoneVisitTracker` |
| 9 | 확정된 사건의 조건 소멸 | `RESOLVE` 1회 발행 | `IncidentReducer` |
| 10 | 서로 다른 규칙의 동시 성립 | 두 사건이 독립적으로 유지되고 하나가 다른 하나를 가리지 않음 | `IncidentReducer` |

시나리오 8과 10이 특히 중요하다. 8은 §2에서 확정한 진입 즉시 판정 정책의 오탐 방어선이고, 10은 baseline의 단일 enum 우선순위가 만들던 마스킹이 재발하지 않음을 보장한다 — baseline `classify_violation`의 주석(`ai/tracking/jetson_vehicle_tracking_baseline.py:543`)이 "여전히 의도한 동작인지 팀 확인이 필요하다"로 그 문제를 스스로 남겨 뒀다.

## 9. 확인이 필요한 항목

문서에 결정으로 적었으나 다른 담당자의 동의가 필요한 것들이다.

| 항목 | 확인 대상 |
|---|---|
| §4.1 baseline 폐기 및 부품 이관 방향 | 412 작성자 |
| §4.3 `IncidentKey`에서 `physical_vehicle_id` 제거 | 412 작성자 |
| §4.4 `parking_events.vehicle_id` nullable 완화 + `PLATE_UNMATCHED` | 백엔드 |
| T-03 사건 upsert API의 요청·응답 형식 | 백엔드 |
| §2 `ParkingZoneType` enum 정렬 (`EV_FAST`/`EV_SLOW`) | 백엔드 — [구역 계약 설계](./2026-07-30-parking-zone-contract-design.md) §5.2(3단계 `ALTER`)에 설계돼 있으나 백엔드 구현·합의는 미완 |
| T-21·T-22 센서·액추에이터 담당 파트 | HW |
| `docs/` 추적 여부 — 이 문서와 참조 문서 5개가 전부 미추적이라 팀원이 링크를 따라갈 수 없다 | 팀 전체 |

마지막 항목은 이 문서의 실효성에 직접 걸린다. 역할 분담을 위해 공유하는 문서인데 참조가 로컬에만 있으면, 읽는 사람이 §4의 결정 근거와 T-13의 리스크 판단을 검증할 수 없다. 최소한 `docs/superpowers/`는 추적 대상으로 올리는 것을 권한다.
