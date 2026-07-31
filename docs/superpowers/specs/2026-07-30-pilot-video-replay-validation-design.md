# 설계: 파일럿 영상 리플레이 기반 위반 판정 검증 하네스

| 항목 | 내용 |
| --- | --- |
| 작성일 | 2026-07-30 (개정: 구역 계약 스펙 정합 반영) |
| 기준 브랜치 | `develop` (`c84e917`) — 최초 작성은 `f7e524f` 기준이었고, `#317 OUT_OF_ZONE` 머지(`b643349`) 반영해 재측정했다 |
| 대상 | `ai/tracking/replay/` (신규), `ai/tracking/jetson_vehicle_tracking_baseline.py` (포맷 이관 + 접근자 1개) |
| 목표 | 녹화된 파일럿 영상으로 기존 ByteTrack 판정 파이프라인이 실제로 동작하는지 눈으로 검증 |
| 선행 문서 | [주차구역 폴리곤 등록·동기화 계약](./2026-07-30-parking-zone-contract-design.md) — 이 문서는 그 계약의 포맷을 따른다 |

---

## 1. 배경 — 무엇이 이미 있고 무엇이 없는가

"차량 인식까지는 되는데 판정 파이프라인이 필요하다"는 인식에서 출발했으나, 확인 결과 **판정 파이프라인은 이미 코드로 존재한다**. 없는 것은 그것을 실행시킬 배선이다.

### 이미 있는 것

`ai/tracking/jetson_vehicle_tracking_baseline.py` (2,149줄, `--self-test` 41개 통과 — `develop` 실측):

| 컴포넌트 | 위치 | 역할 |
| --- | --- | --- |
| `UltralyticsVehicleTracker` | `:974` | YOLOv8 + ByteTrack (`model.track(persist=True)`) → 정규화 `VehicleBox` |
| `ViolationMonitor` | `:515` | 정차시간 누적, 구역 겹침, 위반 판정, 중복 억제, 트랙 유예 |
| `classify_violation` | `:326` | 우선순위 판정 체인 |
| `ZoneRegistry` | `:239` | zones JSON 파싱 |
| `RemapFrameSource` | `:882` | fisheye 왜곡 보정 (임의 inner `FrameSource`를 감싸는 데코레이터) |
| `verify_zone_calibration` | `:1261` | zones 좌표계와 현재 보정 설정의 지문 대조 |
| `FrameSource` / `VehicleTracker` / `ResultPublisher` Protocol | `:472` / `:485` / `:502` | 교체 지점 |

`develop`의 `ViolationStatus`: `NONE`, `OBSERVING`, `RESTRICTED_ZONE`, `LINE_CROSS`, `AISLE_BLOCK`, `DOUBLE_PARK`.
(`OUT_OF_ZONE`, `EV_OVERSTAY` 및 `ParkingZone.allowed_minutes`는 미머지 브랜치 소속. §2.3 참조.)

학습 가중치도 있다: `ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt`.

### 없는 것 — 실행을 막는 3가지

1. **`zones.json`이 리포에 존재하지 않는다.** `--zones-file` 기본값은 `None`이고 `--run`의 필수 인자다(`:1120`). 구역 폴리곤은 판정 로직의 유일한 입력인데, 리포 전체에 구역 정의 파일이 0개다. (계약 스펙 §1도 같은 사실을 확인했다.)
2. **영상 파일 프레임 소스가 없다.** `OpenCvWebcamFrameSource`(`:807`)만 존재해서, 학습에 쓴 `docs/video/video1~3.mp4`를 파이프라인에 넣을 수 없다.
3. **판정 결과를 검증할 수단이 없다.** `StdoutResultPublisher`(`:1081`)가 JSON 한 줄을 찍는 것이 전부다. 오버레이 렌더링이 없어 "왜 그런 판정이 났는지"를 볼 수 없다.

### 파일럿 영상의 성격

축소 모형 주차장을 천장 카메라로 촬영했다. 좌측 주차면 3면 + 하단 사선구역, 우측 주차면 3면 중 1면이 EV 충전구역, 가운데 통로. 어안 왜곡이 눈에 보인다. 판정에 필요한 구역 종류가 모두 포함되어 있다.

| 파일 | 프레임 | fps | 길이 | 해상도 |
| --- | --- | --- | --- | --- |
| `docs/video/video1.mp4` | 3,568 | 30 | 118.9s | 1920×1080 |
| `docs/video/video2.mp4` | 5,433 | 30 | 181.1s | 1920×1080 |
| `docs/video/video3.mp4` | 14,712 | 30 | 490.4s | 1920×1080 |

실행 환경: RTX 4070 Laptop + CUDA (torch 2.6.0+cu124, ultralytics 8.4.108). YOLOv8s 1920×1080이면 전체 23,713프레임을 수 분 내 처리 가능하므로 **프레임 샘플링 없이 전 프레임을 처리한다** — 샘플링하면 ByteTrack의 `track_id` 연속성이 나빠지고, 그 연속성이 바로 검증하려는 대상이다.

---

## 2. 설계를 지배하는 사실들

### 2.1 판정 로직은 벽시계를 쓰지 않는다 → 결정론적 재현이 가능하다

`ViolationMonitor`는 시간을 전부 `detection.captured_at`에서 가져온다. `datetime.now()`는 파일 전체에서 `OpenCvWebcamFrameSource.capture()`(`:843`)와 테스트 2곳에만 등장하며, **판정 로직 내부에는 없다**.

따라서 영상 프레임에 `captured_at = t0 + frame_index / fps`를 찍어주면 판정 전체가 **영상 시간**으로 돌아간다. 고정된 `t0`를 쓰면 같은 영상·같은 설정에서 항상 바이트 단위로 동일한 이벤트가 나온다. 이는 두 가지를 가능하게 한다.

- 실시간을 기다리지 않고 10분짜리 정차 시나리오를 검증할 수 있다.
- 이벤트 출력을 diff해서 **파라미터 변경의 영향을 회귀 검사**할 수 있다.

### 2.2 기본 설정으로는 위반이 절대 발생하지 않는다

`--min-dwell-seconds` 기본값은 **600초(10분)**(`:1138`, FR-PARK-008 확정치)인데 가장 긴 영상이 490초다. 기본값으로 실행하면 어떤 영상에서도 위반이 뜰 수 없고, 그 결과 "위반 0건"을 정상 동작으로 오독할 위험이 있다.

→ 검증 시에는 20~30초로 낮춘다(기존 CLI 인자로 가능). 그리고 **`min_dwell_seconds`가 영상 길이보다 길면 경고를 남긴다**(§7).

### 2.3 구역 계약 스펙이 zones 파일 포맷을 바꾼다 → 선채택한다

[구역 계약 스펙](./2026-07-30-parking-zone-contract-design.md) §9가 `--zones-file` 포맷을 서버 응답과 통일하기로 확정했다. 그 변경을 나중에 하면 이 하네스가 만든 zones 파일·픽스처·오버레이 라벨이 전부 재작업 대상이 되므로, **이 작업에서 새 포맷을 선채택한다**(§3에서 Task 1로 분리).

계약 스펙 §9의 항목 중 이 작업에 포함하는 것과 제외하는 것:

| 계약 스펙 §9 항목 | 이 작업 | 근거 |
| --- | --- | --- |
| `_parse_zone` camelCase 키 | **포함** | 로컬 파일만으로 완결. 백엔드 불필요 |
| `ParkingZone.zone_id` `str`→`int`, `zone_number` 신설 | **포함** | 위와 같음 |
| `ViolationEvent.zone_id` `int`, `zone_number` 추가 | **포함** | 위와 같음 |
| `calibration_fingerprint` 출력 키 camelCase | **포함** | 위와 같음 |
| `verify_zone_calibration` → `normalize_fingerprint` | **포함** | 계약 스펙 §13이 "다른 변경과 독립적이라 먼저 넣어도 된다"고 명시 |
| `ZoneRegistry` 서버 GET·캐시 경로 | **제외** | `GET /api/hw/parking-zones`가 아직 없다. 계약 스펙 §8.1의 신설 CLI 인자도 함께 제외 |

계약 스펙 §8.1이 `--zones-file`을 최우선 우선순위로 **유지**하기로 했고 근거가 "개발 / `--self-test` / 오프라인"이므로, 파일 기반으로 도는 이 하네스는 서버 경로가 생긴 뒤에도 그대로 유효하다.

미머지 브랜치(#317 `OUT_OF_ZONE`, #319 `EV_OVERSTAY`/`allowed_minutes`)와의 관계:

- 오버레이는 `ViolationStatus`를 enum으로 순회하므로 새 상태가 자동 표시된다 (색상 맵 미등록 상태는 빨강)
- `annotate_zones`는 `--allowed-minutes`가 주어진 EV 구역에만 `allowedMinutes`를 쓴다 → `develop`에서는 파서가 무시하고 #319 머지 후에는 그대로 동작한다 (전방 호환)
- **충돌 위험**: Task 1이 `ParkingZone`과 `ViolationEvent`를 수정하는데 #319도 `ParkingZone`을, #317도 `ViolationStatus`/`classify_violation`을 수정 중이다. Task 1을 시작하기 전에 두 MR의 머지 여부를 확인하고, 머지 임박이면 그 뒤로 미룬다 (§9)

### 2.4 계약 스펙에서 조정이 필요한 두 지점

**(a) 로컬 zones 파일의 `zoneId` 출처가 없다.** 계약 스펙 §9는 `--zones-file` 포맷을 GET 응답 `result`와 동일하게 통일한다고 했는데, `result`의 `zoneId`(§6.2)는 DB가 AUTO_INCREMENT로 발급한다. 반면 POST 바디(§6.1)에는 `zoneId`가 없다. 따라서 POST를 한 번도 하지 않은 상태에서 만든 로컬 파일은 `zoneId`를 받아올 곳이 없다.

→ **결정**: `annotate_zones`는 `zoneId`를 1부터 순번으로 로컬 발급하고, 파일에 `"source": "local"`을 넣어 서버 발급이 아님을 표시한다. 이 값은 리플레이 검증에서 구역 식별에만 쓰이고 백엔드로 나가지 않는다. 계약 스펙 §6.1의 시드 POST 바디는 이 파일에서 `zoneId`와 `source`를 뺀 것이라, 계약 구현 시점에 간단한 변환으로 파생된다.

**(b) 계약 스펙 §2가 폴리곤 클릭 도구를 제외했다.** §12 한계 3도 "폴리곤 좌표 찍기는 수동이다"로 남겨뒀다. 이 작업은 그 한계를 해소하는 `annotate_zones`를 만든다.

→ **결정**: 계약 스펙의 제외 근거는 "관리자 웹이 없어 UI를 넣으면 범위가 서브프로젝트급으로 커진다"였다. `annotate_zones`는 관리자 웹이 아니라 **개발자용 로컬 CLI**이므로 그 근거에 해당하지 않고, 산출물이 §6.1 POST 바디로 바로 파생되어 §7.1의 "provenance 붙여넣기" 절차를 자동화한다. 계약 스펙 §2 제외 항목과 §12 한계 3을 이 문서로 갱신한다.

---

## 3. 아키텍처

```
VideoFileFrameSource ①
  └→ RemapFrameSource          (기존, 무수정)
       └→ UltralyticsVehicleTracker (기존, 무수정 / best.pt)
            └→ ViolationMonitor      (포맷 이관 + 접근자 1개)
                 ├→ OverlayWriter ③        → out/*_overlay.mp4
                 └→ JsonlResultPublisher ④ → out/*_events.jsonl

annotate_zones ②  →  ai/tracking/zones_pilot.json
```

### 임포트·실행 규약 (실측)

`ai/`와 `ai/tracking/`에는 `__init__.py`가 **없다.** baseline은 `import calibration_utils`(맨 모듈명)를 하고, `extract_pilot_frames.py`도 `from calibration_utils import ...`를 한다. 즉 이 디렉터리는 패키지가 아니라 **`sys.path`에 직접 올라가는 스크립트 디렉터리**다. `ai/training/tests/conftest.py:9`도 `ai/tracking`을 `sys.path`에 넣는 방식으로 이 규약을 따른다.

따라서 `python -m ai.tracking.replay`는 동작하지 않는다. 기존 규약대로 **`ai/tracking/`에 진입 스크립트를 두고 리포 루트에서 실행**한다 — Python이 스크립트의 디렉터리를 `sys.path[0]`에 넣으므로 `import jetson_vehicle_tracking_baseline`, `from replay.video_source import ...`가 모두 동작하고, `docs/video/video1.mp4` 같은 상대 경로도 리포 루트 기준으로 맞는다.

pytest는 `conftest.py`가 이미 `ai/tracking`을 `sys.path`에 넣으므로 `from replay.video_source import ...`가 **conftest 수정 없이** 동작한다.

| 명령 | 실행 위치 |
| --- | --- |
| `python ai/tracking/annotate_zones.py ...` | 리포 루트 |
| `python ai/tracking/replay_pilot_video.py ...` | 리포 루트 |
| `python ai/tracking/jetson_vehicle_tracking_baseline.py --self-test` | 리포 루트 (41개) |
| `python -m pytest tests -v` | `ai/training/` (README `:29`) |

### 왜 별도 모듈인가

`ai/tracking/replay/` 패키지로 분리한다. 근거:

- baseline 파일 헤더(`:35-39`)에 "단독 실행 파일이 아니다 — `calibration_utils.py`와 함께 복사해야 한다", "cv2가 필요한 테스트는 `--self-test`가 아니라 `ai/training/tests/`(pytest)에 있다"는 **모듈 분리 전례가 이미 있다**.
- replay/annotate는 **개발·검증 도구**이며 Jetson 런타임에 필요 없다. 배포 산출물을 무겁게 할 이유가 없다.
- baseline이 2,149줄이고 진행 중인 브랜치가 같은 파일을 수정 중이다.
- Protocol 뒤에 I/O를 격리한다는 baseline의 원래 설계 의도(`:9-12`)가 정확히 이 확장을 위한 것이다.

### 파일 구조

```
ai/tracking/
  jetson_vehicle_tracking_baseline.py   # Task 1(포맷 이관) + track_snapshot()
  calibration_utils.py                  # 무수정
  camera_calibration.json               # 무수정
  zones_pilot.json                      # ② 산출물, 커밋 대상
  annotate_zones.py                     # 진입 스크립트 ②
  replay_pilot_video.py                 # 진입 스크립트 (replay CLI + 사전 점검 §7)
  replay/
    __init__.py
    video_source.py       # VideoFileFrameSource, EndOfVideo
    overlay.py            # OverlayWriter
    jsonl_publisher.py    # JsonlResultPublisher
    zone_annotator.py     # 대화형 폴리곤 클릭 로직 (테스트 대상)

ai/training/tests/
  test_zone_format_migration.py    # Task 1
  test_replay_video_source.py
  test_replay_annotate_zones.py
  test_replay_overlay.py
  test_replay_publisher.py
  test_replay_determinism.py
```

---

## 4. Task 1 — zones 포맷 이관 (계약 스펙 §9 로컬 부분)

### 4.1 변경 대상과 실측 파급 범위

> 아래 라인 번호는 최초 작성 시점(`f7e524f`) 기준이라 현재와 어긋난다. **정확한 위치는 [구현 계획](../plans/2026-07-30-pilot-video-replay-validation.md) Task 1을 보라** — `c84e917` 기준으로 재측정되어 있다. 구조적 결론(생성 지점 2곳, 헬퍼 경유 47개 호출, 단정문 13개)은 그대로 유효하다.

`ParkingZone`을 생성하는 지점은 **2곳뿐**이다: `_parse_zone`(`:268`)과 테스트 헬퍼 `make_zone`(`:1338`). 47개 테스트 호출이 모두 헬퍼를 경유한다.

| 위치 | 변경 |
| --- | --- |
| `:234` | `ParkingZone.zone_id: str` → `zone_id: int`, `zone_number: str` 추가 |
| `:243` | `_zones: dict[str, ...]` → `dict[int, ...]` |
| `:263-268` | camelCase 키 읽기 (`zoneId`/`zoneNumber`/`zoneType`/`polygon`/`allowedMinutes`) |
| `:275-278` | `get(zone_id: int)` |
| `:439` | `ViolationEvent.zone_id: int \| None`, `zone_number: str \| None` 추가 |
| `:706-747` | `best_claimant_by_zone_id`/`pending_home_zone_ids` 타입 `str` → `int` (기계적) |
| `:770` | 이벤트 생성 시 `zone_number`도 채움 |
| `:855-869` | `calibration_fingerprint` 출력 키 camelCase (`calibrationSha256`, `balance`) |
| `:1091` | `StdoutResultPublisher`가 사람이 읽는 라벨로 `zone_number` 사용 |
| `:1261-1283` | `verify_zone_calibration`이 `normalize_fingerprint` 경유 비교 |
| `:1337-1338` | `make_zone(zone_number: str, ...)` — **`zone_id`를 내부 카운터로 자동 발급** |
| 13개 단정문 | `.zone_id == "GEN-01"` → `.zone_number == "GEN-01"` (`:1384`, `:1406`, `:1431`, `:1442`, `:1451`, `:1482`, `:1491`, `:1500`, `:1540`, `:1579`, `:1608`, `:1689`, `:1716`) |
| `:2080-2097` | JSON 픽스처 2개를 새 포맷으로 |
| `ai/training/tests/test_zone_calibration_provenance.py:36` | JSON 픽스처 1개를 새 포맷으로 |

`make_zone`이 `zone_id`를 자동 발급하면 **47개 호출 지점은 손대지 않아도 된다.** 실제 수정은 위 표의 ~15개 지점 + 13개 단정문 이름 변경이며, 단정문은 전부 기계적이다.

### 4.2 `normalize_fingerprint`

계약 스펙 §7.2를 그대로 구현한다.

```python
def normalize_fingerprint(raw: Mapping[str, Any]) -> dict[str, Any]:
    """서버·캐시·사이드카에서 온 지문을 비교 가능한 정규형으로 바꾼다."""

    if not bool(raw.get("remap", False)):
        return {"remap": False}          # remap=False면 나머지 필드는 보지 않는다
    return {
        "remap": True,
        "calibrationSha256": str(raw["calibrationSha256"]).lower(),
        "balance": round(float(raw["balance"]), 6),
    }
```

이것이 막는 실패는 계약 스펙 §7.2의 두 함정이다 — `{"remap": false}` 한 키만 있는 형태 vs 세 키가 null로 채워진 형태의 불일치, 그리고 `0.5` vs `0.500000`.

### 4.3 zones 파일 포맷 (신규, 계약 스펙 §6.2 `result` 형태)

```json
{
  "source": "local",
  "cameraCode": "PILOT-VIDEO",
  "calibration": { "remap": true, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5 },
  "zones": [
    { "zoneId": 1, "zoneNumber": "GEN-01", "zoneType": "GENERAL",
      "allowedMinutes": null,
      "polygon": [[0.26,0.03],[0.39,0.03],[0.39,0.18],[0.26,0.18]] },
    { "zoneId": 2, "zoneNumber": "EV-01", "zoneType": "EV_FAST",
      "allowedMinutes": 120,
      "polygon": [[0.64,0.40],[0.81,0.40],[0.81,0.57],[0.64,0.57]] }
  ]
}
```

`allowedMinutes`는 `develop`의 `_parse_zone`이 무시하고 #319 머지 후 사용된다(§2.3).

---

## 5. Task 2 — 프레임 소스와 구역 정의 도구

### ① `VideoFileFrameSource` (`replay/video_source.py`)

**무엇을 하는가** — mp4를 프레임 단위로 읽어 `CapturedFrame`을 만든다. 영상 시간을 `captured_at`에 찍는다.

**어떻게 쓰는가**
```python
src = VideoFileFrameSource(
    path=Path("docs/video/video1.mp4"),
    t0=datetime(1970, 1, 1, tzinfo=timezone.utc),   # 기본값
    start_seconds=0.0,
    end_seconds=None,
)
src.open()
frame = src.capture()   # 영상 끝이면 EndOfVideo 발생
src.close()
```

**무엇에 의존하는가** — cv2, baseline의 `CapturedFrame`/`FrameSource`/`BaselineError`.

**계약**
- `captured_at == t0 + timedelta(seconds=frame_index / fps)`, `frame_index`는 0부터
- `frame_id`는 1부터 단조증가 (`OpenCvWebcamFrameSource`와 동일한 관례)
- `image`는 RGB uint8 — `RemapFrameSource`와 트래커가 기대하는 형식
- 프레임 소진 시 `EndOfVideo` 발생. 재호출해도 계속 `EndOfVideo`
- `start_seconds`/`end_seconds`로 구간을 자를 수 있다(`extract_pilot_frames.py`가 "유효 구간 컷오프" 개념을 이미 쓴다). `end_seconds`를 넘으면 `EndOfVideo`
- `fps`가 0 또는 비유한값이면 `open()`에서 `BaselineError` — `captured_at`이 무의미해지면 판정 전체가 무의미해지므로 조용히 진행하지 않는다

**왜 `RemapFrameSource`를 재사용하는가** — `RemapFrameSource._build_maps`(`:949`)는 `load_calibration` → `scale_K` → `fisheye.estimateNewCameraMatrixForUndistortRectify` → `initUndistortRectifyMap` 순서로 맵을 만드는데, 이는 학습 프레임을 만든 `extract_pilot_frames.py`(`:28-45`)와 **완전히 동일한 경로**다. `scale_K`가 캘리브레이션 해상도 2560×1440을 영상 해상도 1920×1080으로 스케일링하는 것까지 같다. 새 remap 코드를 쓰면 안 되고, 감싸기만 하면 학습 시점의 좌표계가 그대로 재현된다.

계약 스펙 §4가 "기준 프레임 = fisheye remap 보정을 통과한 뒤의 프레임"이며 "보정 전 프레임에서 찍은 폴리곤을 쓰면 아무 에러 없이 최대 133px 어긋난다"고 경고한 바로 그 지점이다.

### ② `annotate_zones` (`replay/annotate_zones.py`)

**무엇을 하는가** — 보정된 프레임 한 장을 띄우고 마우스 클릭으로 구역 폴리곤을 찍어 zones 파일을 생성한다. 계약 스펙 §12 한계 3(수동 좌표 계산)을 대체한다.

**어떻게 쓰는가**
```
python ai/tracking/annotate_zones.py \
  --video docs/video/video1.mp4 \
  --frame-seconds 5 \
  --calibration ai/tracking/camera_calibration.json \
  --remap-balance 0.5 \
  --camera-code PILOT-VIDEO \
  --out ai/tracking/zones_pilot.json
```

`--frame-seconds`는 폴리곤을 찍을 기준 프레임의 영상 내 시각이다(예: 5 → 5초 지점). 구역은 고정이므로 어느 프레임이든 되지만, 차량이 구역을 가리지 않는 시점을 고르는 것이 좋다.

조작:

| 입력 | 동작 |
| --- | --- |
| 좌클릭 | 폴리곤 점 추가 |
| 우클릭 / `Backspace` | 마지막 점 취소 |
| `Enter` | 현재 폴리곤 확정 → 구역 타입·번호 프롬프트 |
| `1`~`6` | `GENERAL` / `DISABLED` / `EV_FAST` / `EV_SLOW` / `AISLE` / `ENTRY_EXIT` |
| `u` | 마지막 확정 구역 취소 |
| `s` | 저장 후 종료 |
| `Esc` | 저장 없이 종료 |

**어떻게 좌표계를 보증하는가** — 프레임을 `VideoFileFrameSource` + `RemapFrameSource`로 뽑는다. replay와 **같은 코드 경로**를 쓰므로 좌표계가 구조적으로 일치한다. 그리고 `calibration_fingerprint()`(`:855`, Task 1에서 camelCase로 통일)를 호출해 결과의 `calibration` 필드에 넣는다 → `verify_zone_calibration`이 통과한다.

**계약**
- 폴리곤 점은 정규화 좌표 `[0,1]` — 계약 스펙 §4의 좌표계 계약을 따른다
- `zoneId`는 1부터 순번 발급, `"source": "local"` 표시 (§2.4(a))
- `zoneNumber`는 타입 접두어 + 순번으로 자동 생성하고 프롬프트에서 덮어쓸 수 있다
- 3점 미만 폴리곤은 확정을 거부한다 (`NormalizedPolygon.__post_init__`(`:106`)이 어차피 거부하므로 파일을 쓰기 전에 막는다)
- 구역 0개면 저장하지 않는다 (`from_file`이 빈 목록을 거부 `:256`)
- `zoneNumber` 중복은 확정 시 거부한다 — 계약 스펙 §6.1이 `zone_number`를 전역 UNIQUE로 두고 있고, `ZoneRegistry`는 조용히 덮어쓴다(`:243`)
- `EV_FAST`/`EV_SLOW`는 `allowedMinutes`를 필수로 입력받는다 (계약 스펙 §5.3), `AISLE`/`ENTRY_EXIT`는 항상 null
- 기존 `--out` 파일이 있으면 덮어쓰기 전에 확인을 받는다
- 저장 직후 자기 산출물을 스스로 검증한다 — `ZoneRegistry.from_file()`로 다시 읽고 `verify_zone_calibration`을 통과시킨다. 실패하면 에러로 알린다. 이렇게 해야 Task 2가 Task 3 없이 독립적으로 완료 판정이 된다

---

## 6. Task 3 — 리플레이 하네스

### `ViolationMonitor.track_snapshot()` (baseline 추가)

오버레이가 매 프레임 "이 차가 몇 초 정차했고 판정 상태가 뭔지"를 그려야 하는데, `update()`는 중복 억제 때문에 **새로 발생한 이벤트만** 반환하고 `_tracks`는 private이다. 읽기 전용 접근자 하나를 추가한다. 약 10줄.

```python
@dataclass(frozen=True)
class TrackSnapshot:
    """오버레이·디버깅용 트랙 상태 스냅샷 (읽기 전용)."""
    track_id: int
    dwell_seconds: float
    open_violation: ViolationStatus

def track_snapshot(self, now: datetime) -> dict[int, TrackSnapshot]:
    """현재 트랙별 정차 상태를 반환한다. 판정에 영향을 주지 않는다."""
```

**왜 재계산하지 않는가** — 검증 도구가 판정 로직을 이중 구현하면 화면에 보이는 값과 실제 판정이 갈라질 수 있다. 그러면 검증이 거짓말을 하게 된다. 오버레이는 판정의 **결과를 보여주는 것**이어야 하고 **판정을 다시 하는 것**이어서는 안 된다.

**왜 `_tracks`를 직접 읽지 않는가** — private 내부 구조에 의존하면 baseline 리팩터나 다른 사람의 MR에 조용히 깨진다.

`dwell_seconds`는 `(now - state.stationary_since).total_seconds()`로, `update()`가 내부에서 쓰는 것과 같은 식이다(`:701`).

`plate_number`는 넣지 않는다. replay에는 게이트 OCR 입차 이벤트를 공급하는 경로가 없어 항상 `None`이므로 화면에 표시할 값이 없다.

### ③ `OverlayWriter` (`replay/overlay.py`)

**무엇을 하는가** — 프레임 위에 구역 폴리곤, bbox, `track_id`, 정차초, 현재 판정 상태를 그려 mp4로 인코딩한다.

```python
writer = OverlayWriter(path=Path("out/video1_overlay.mp4"), fps=30.0,
                       frame_size=(1920, 1080), zones=registry)
writer.open()                                    # 인코더를 여기서 열고 실패하면 즉시 에러
writer.write(frame, detections, snapshot, events)
writer.close()
```

| 요소 | 표현 |
| --- | --- |
| 구역 폴리곤 | 타입별 색 + `zoneNumber` 라벨. `AISLE`은 점선, 전용구역(`DISABLED`/`EV_*`)은 굵은 실선 |
| bbox | 판정 상태별 색 — `NONE` 회색, `OBSERVING` 노랑, 위반 상태 빨강 |
| 트랙 라벨 | `#<track_id> <dwell>s <status>` |
| 신규 이벤트 | 해당 프레임에 배너 표시 (스크럽으로 찾기 쉽게) |
| 프레임 정보 | 좌상단에 `frame_id`, 영상 시각, 누적 이벤트 수 |

**계약**
- 출력 프레임 수 == 입력 프레임 수
- `open()`에서 `cv2.VideoWriter`가 열리지 않으면 즉시 `BaselineError` — 14,712프레임을 다 돌린 뒤 실패하는 것을 막는다
- 프레임을 수정하지 않는다 (복사본에 그린다) — 같은 배열을 트래커가 참조할 수 있고 `RemapFrameSource`는 dst 버퍼를 재사용한다(`:966-970`)
- 라벨은 `zoneNumber`(사람용)를 쓴다. `zoneId`는 정수라 화면에서 구역을 식별하기 어렵다

### ④ `JsonlResultPublisher` (`replay/jsonl_publisher.py`)

**계약**
- baseline의 `ResultPublisher` Protocol 구현 (`publish(event)`)
- 기존 `to_jsonable()`(`:454`)을 재사용한다 — 직렬화 규칙이 `StdoutResultPublisher`와 갈라지면 검증 결과를 실제 발행 형식과 비교할 수 없다
- `sort_keys=True`, `ensure_ascii=False`, 고정 소수 포맷 → **바이트 단위 결정론** (§2.1, §8의 결정론 테스트가 이에 의존한다)
- 컨텍스트 매니저로 파일 핸들을 관리한다

### replay 실행

```
python ai/tracking/replay_pilot_video.py \
  --video docs/video/video1.mp4 \
  --zones-file ai/tracking/zones_pilot.json \
  --calibration ai/tracking/camera_calibration.json \
  --remap-balance 0.5 \
  --model-path ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt \
  --min-dwell-seconds 20 \
  --out-video out/video1_overlay.mp4 \
  --out-events out/video1_events.jsonl
```

```python
zones = ZoneRegistry.from_file(args.zones_file)
verify_zone_calibration(args)            # 좌표계 불일치면 여기서 중단
warn_if_dwell_exceeds_video(...)         # §2.2
source = RemapFrameSource(inner=VideoFileFrameSource(...), calibration_path=..., balance=...)
tracker = UltralyticsVehicleTracker(...)
monitor = ViolationMonitor(zones, ...)   # 기본값은 baseline에서 import
overlay = OverlayWriter(...); events = JsonlResultPublisher(...)

while True:
    try:
        frame = source.capture()
    except EndOfVideo:
        break
    detections = tracker.track(frame)
    new_events = monitor.update(detections)
    snapshot = monitor.track_snapshot(frame.captured_at)
    for e in new_events:
        events.publish(e)
    overlay.write(frame, detections, snapshot, new_events)
```

**판정 파라미터 기본값은 baseline에서 import한다.** replay CLI가 자기 기본값을 따로 정의하면 두 값이 갈라져서 검증 결과가 실제 런타임 동작과 달라진다. baseline `build_parser()`의 값을 단일 출처로 삼고 replay는 override만 허용한다.

### 산출물 위치

| 산출물 | 위치 | 커밋 |
| --- | --- | --- |
| 구역 정의 | `ai/tracking/zones_pilot.json` | O — 설정이고 재현에 필요하다 |
| 오버레이 mp4 | `out/` | X — 바이너리이고 크다. `.gitignore` 추가 |
| 이벤트 JSONL | `out/` | X — 위와 같음. 검증 기록에는 요약을 인용한다 |
| 검증 결과 기록 | `docs/superpowers/reviews/` | `docs/`는 미추적 유지 (팀 결정) |

---

## 7. 에러 처리

| 상황 | 처리 | 근거 |
| --- | --- | --- |
| zones 좌표계 불일치 | `verify_zone_calibration`이 `BaselineError`로 즉시 중단 | 최대 133px 어긋난 폴리곤으로 판정하면 결과가 전부 무의미 (계약 스펙 §4) |
| zones에 `calibration` 지문 없음 | 경고 후 통과 (기존 `:1271-1278` 동작 유지, 계약 스펙 §7.3도 동일) | 하위호환. `annotate_zones` 산출물에는 항상 지문이 있다 |
| `min_dwell_seconds` > 영상 길이 | **경고 로그** 후 진행 | 위반이 발생할 수 없는 설정. 침묵하면 "0건"을 정상으로 오독한다 |
| 영상 fps가 0/비유한값 | `open()`에서 `BaselineError` | `captured_at`이 무의미해지면 판정 전체가 무의미 |
| 캘리브레이션 해상도 ≠ 영상 해상도 | `scale_K`가 처리, INFO 로그 (기존 동작) | 2560×1440 → 1920×1080이 정상 경로 |
| 폴리곤 3점 미만 | `annotate_zones`가 확정 거부 | 파일을 쓰고 나서 실패하면 작업이 날아간다 |
| `zoneNumber` 중복 | `annotate_zones`가 확정 거부 | 계약 스펙 §6.1의 전역 UNIQUE 규칙, `ZoneRegistry`가 조용히 덮어쓴다(`:243`) |
| `EV_*`에 `allowedMinutes` 누락 | `annotate_zones`가 확정 거부 | 계약 스펙 §5.3 |
| 출력 mp4 인코더 열기 실패 | 루프 시작 전 `BaselineError` | 14,712프레임 처리 후 실패는 낭비 |
| 출력 디렉터리 없음 | 자동 생성 | |
| 트랙 없는 프레임 | `monitor.update([])` 정상 호출 | 기존 유예 로직이 처리한다 |
| `Ctrl+C` | mp4/JSONL을 `finally`에서 닫는다 | 중단해도 지금까지 쓴 프레임을 볼 수 있어야 한다 |

---

## 8. 테스트 전략

### 유지할 경계

`--self-test`는 "하드웨어·의존성 없이 도는" 성질을 유지한다(baseline 헤더 `:37-39`). cv2가 필요한 것은 `ai/training/tests/`(pytest)로 보낸다 — remap 테스트가 이미 그 전례다.

### baseline `--self-test`에 추가 (cv2 불필요)

Task 1:
- `_parse_zone`이 camelCase 키를 읽고 `zone_id`가 int, `zone_number`가 보존된다
- snake_case 구 포맷은 `BaselineError`로 거부된다 (조용히 무시하면 구 파일이 빈 레지스트리를 만든다)
- `ViolationEvent`에 `zone_number`가 실린다
- **기존 41개 테스트가 전부 통과한다** — 이관이 판정 동작을 바꾸지 않았음의 증거

Task 3:
- `track_snapshot()`이 `update()`와 같은 `dwell_seconds`를 반환한다
- `track_snapshot()`이 `open_violation`을 반영한다
- `track_snapshot()`이 판정에 영향을 주지 않는다 — 호출 전후로 `update()` 결과가 같다

### `ai/training/tests/` (pytest)

**`test_zone_format_migration.py`** (Task 1) — 계약 스펙 §11.1의 지문 정규화 항목
- `{"remap": false}` vs `{"remap": false, "calibrationSha256": null, "balance": null}` → 동등
- `0.5` vs `0.500000` → 동등
- sha 불일치 / balance 불일치 → 거부
- `calibration_fingerprint` 출력 키가 camelCase

**`test_replay_video_source.py`** (Task 2)
- 합성 mp4(cv2로 10프레임 생성)에서 `captured_at == t0 + i/fps` 정확 일치
- `frame_id`가 1부터 단조증가
- 프레임 소진 후 `EndOfVideo`, 재호출해도 `EndOfVideo`
- `start_seconds`/`end_seconds` 구간 자르기
- fps 0인 영상 → `BaselineError`

**`test_replay_annotate_zones.py`** (Task 2)
- 클릭 좌표 시퀀스를 주입 → 생성된 JSON이 `ZoneRegistry.from_file()`로 읽힌다
- 생성된 JSON이 같은 `--calibration`/`--remap-balance`로 `verify_zone_calibration`을 통과한다
- 다른 `--remap-balance`로 검증하면 `BaselineError` (지문이 실제로 작동함을 고정)
- 2점 폴리곤 거부, `zoneNumber` 중복 거부, `EV_*` `allowedMinutes` 누락 거부, 구역 0개면 저장 안 함
- `zoneId`가 1부터 순번, `source == "local"`

**`test_replay_determinism.py`** (Task 3) — 이 검증의 토대
- 합성 영상 + 스텁 트래커로 replay 2회 실행 → `events.jsonl` **바이트 동일**
- `t0`를 바꾸면 이벤트 시각이 정확히 그만큼 이동한다 (영상 시간 기반임을 고정)

**`test_replay_publisher.py`** (Task 3)
- 이벤트 → JSON 한 줄, `to_jsonable` 왕복
- 같은 이벤트를 두 번 쓰면 두 줄이 바이트 동일

**`test_replay_overlay.py`** (Task 3)
- 출력 프레임 수 == 입력 프레임 수, mp4가 다시 열린다
- 입력 프레임 배열을 변경하지 않는다
- 인코더 열기 실패 시 `open()`에서 에러
- 픽셀 내용은 검증하지 않는다 — 그림의 정확성은 사람이 보는 것이 목적이다

### 자동 테스트가 증명하지 못하는 것

위 테스트는 **배선이 맞다**까지만 증명한다. **판정이 맞다**는 오버레이를 사람이 봐야 한다. 영상 3개를 돌려 기록할 항목:

1. **True positive** — 실제 위반 상황에서 이벤트가 뜨는가
2. **False positive** — 안 떠야 할 때 뜨는가. 특히 통로 통과 중 `AISLE_BLOCK`, 정착 전 `LINE_CROSS` → `DOUBLE_PARK` 플래핑
3. **`track_id` 연속성** — 중간에 끊기는가. 끊기면 `stationary_since`가 리셋되어(`:679`) 위반이 영구히 발생하지 않는다. baseline 헤더 `:25-29`가 이미 우려로 적어둔 항목이며 **이 검증의 최대 수확이 될 부분**이다
4. **임계값 적정성** — `min_overlap_ratio` 0.40, `spot_intrusion_ratio` 0.15, `movement_epsilon` 0.01이 모형 스케일에서 타당한가. 세 값 모두 코드 주석에 "현장 데이터로 재검증 필요"라고 적혀 있다

기록은 `docs/superpowers/reviews/`에 남긴다.

---

## 9. 범위 밖

- **`ZoneRegistry` 서버 GET·캐시 경로 + 계약 스펙 §8.1 신설 CLI 인자** — `GET /api/hw/parking-zones`가 아직 없다. 계약 스펙 구현 시
- **백엔드 전부** (V2 마이그레이션, `POST /internal/zones`, `GET /api/hw/parking-zones`, `ErrorCode` 추가) — 계약 스펙 §13 순서 1~3
- **시드 POST 변환** — `zones_pilot.json`에서 `zoneId`/`source`를 뺀 POST 바디 파생. 백엔드 엔드포인트가 생긴 뒤 (§2.4(a))
- **실시간 웹캠/Jetson 구동** — `run_monitor`가 이미 있다. 이 검증으로 파라미터를 확정한 뒤가 순서
- **판정 규칙 자체의 변경** — 이 작업은 기존 판정을 **관찰**하는 것이 목적이다. 검증 결과로 규칙을 바꿔야 한다면 별도 Task (검증 도구와 검증 대상을 같은 MR에서 바꾸면 무엇이 개선인지 알 수 없다)
- **baseline 모듈 분해 리팩터** — 진행 중인 브랜치와 전면 충돌한다
- **카메라 물리 이동 감지** — 계약 스펙 §12 한계 1, 별도 후속 스펙

---

## 10. 브랜치 분할

1 Jira Task = 1 브랜치 = 1 MR 규칙에 따라 셋으로 나눈다. 순서 의존이므로 stacked branch로 만든다.

**Task 1 — zones 포맷 이관** (§4)
- baseline: `ParkingZone`/`ViolationEvent` 필드, `_parse_zone` camelCase, `calibration_fingerprint` camelCase, `normalize_fingerprint` + `verify_zone_calibration`, `make_zone` 헬퍼, 13개 단정문, JSON 픽스처 3개
- `ai/training/tests/test_zone_format_migration.py`
- **완료 조건**: `--self-test` 41개 + 신규가 전부 통과하고, pytest zone 테스트 9개가 통과한다
- **선행 확인**: #317/#319 머지 상태. 두 MR이 `ParkingZone`/`ViolationStatus`를 수정 중이므로 머지 임박이면 그 뒤로 미룬다 (§2.3)

**Task 2 — 프레임 소스 + 구역 정의 도구** (§5, Task 1 위에 stack)
- `replay/__init__.py`, `replay/video_source.py`, `replay/annotate_zones.py`
- `test_replay_video_source.py`, `test_replay_annotate_zones.py`
- 산출물: `ai/tracking/zones_pilot.json` (실제로 클릭해서 만든 파일)
- **완료 조건**: `zones_pilot.json`이 `ZoneRegistry.from_file()`로 읽히고 `verify_zone_calibration`을 통과한다

**Task 3 — 리플레이 하네스** (§6, Task 2 위에 stack)
- baseline `track_snapshot()` + self-test
- `replay/overlay.py`, `replay/jsonl_publisher.py`, `replay/__main__.py`
- `test_replay_overlay.py`, `test_replay_publisher.py`, `test_replay_determinism.py`
- **완료 조건**: 영상 3개에 대해 오버레이 mp4와 이벤트 JSONL이 생성되고, 같은 설정 재실행 시 JSONL이 바이트 동일하다

**후속 (별도 Task)** — 오버레이를 사람이 보고 §8의 4개 항목을 `docs/superpowers/reviews/`에 기록한다. 이것이 이 작업 전체의 목적이며, 판정 규칙 조정은 그 결과에 따라 또 별도 Task로 분리한다.

---

## 11. 계약 스펙에 반영한 갱신 (완료)

이 문서의 결정에 따라 [구역 계약 스펙](./2026-07-30-parking-zone-contract-design.md)을 아래와 같이 갱신했다(2026-07-30).

| 계약 스펙 위치 | 갱신 내용 |
| --- | --- |
| §2 제외 항목 | "폴리곤 좌표를 찍는 GUI/CLI 도구" 제외를 해제. 개발자용 로컬 CLI는 관리자 웹 에디터와 범위가 다르다 (§2.4(b)) |
| §12 한계 3 | "폴리곤 좌표 찍기는 수동이다"를 해소로 표시. 좌표계 일치를 사람의 주의력이 아니라 같은 코드 경로로 보장한다는 점을 명시 |
| §9 `--zones-file` 포맷 통일 | 로컬 파일의 `zoneId` 출처를 명시 — 1부터 로컬 발급 + `"source": "local"` (§2.4(a)). 서버 발급 `zoneId`는 이후 GET 응답이 캐시를 덮어쓸 때 반영된다 |
| §9 AI 쪽 변경 표 | 371에서 이관 완료된 항목을 표시. 남은 것은 `ZoneRegistry` 서버 GET·캐시 경로뿐 |
| §13 구현 순서 | 순서 4~5가 Jira 371로 먼저 완료됨을 반영. 순서 7의 좌표 산출 수단을 `annotate_zones.py`로 교체. 319 리베이스 필요성 명시 |

## 12. Jira 매핑

| Task | Jira | 브랜치 |
| --- | --- | --- |
| Task 1 (§4) | 371 | `feature/ai/371-zone-format-migration` |
| Task 2 (§5) | 372 | `feature/ai/372-zone-annotator` |
| Task 3 (§6) | 373 | `feature/ai/373-replay-validation` |
