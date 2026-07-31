# 파일럿 영상 리플레이 검증 하네스 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 녹화된 파일럿 영상(`docs/video/*.mp4`)을 기존 ByteTrack 판정 파이프라인에 흘려넣어, 위반 판정이 실제로 맞는지 오버레이 영상과 이벤트 로그로 검증할 수 있게 만든다.

**Architecture:** 판정 로직(`ViolationMonitor`)은 이미 존재하며 시간을 전부 `detection.captured_at`에서 가져오므로 손대지 않는다. 영상 프레임에 영상 시간(`t0 + frame_index/fps`)을 찍는 `FrameSource` 구현 하나와, 결과를 그리는 `ResultPublisher`/오버레이 구현을 기존 Protocol 뒤에 새로 끼운다. 구역 폴리곤은 대화형 클릭 도구로 만들며, 파일 포맷은 [구역 계약 스펙](../specs/2026-07-30-parking-zone-contract-design.md) §6.2를 선채택한다.

**Tech Stack:** Python 3, OpenCV(cv2), Ultralytics YOLOv8 + ByteTrack, unittest(`--self-test`), pytest

**설계 문서:** [`docs/superpowers/specs/2026-07-30-pilot-video-replay-validation-design.md`](../specs/2026-07-30-pilot-video-replay-validation-design.md)

## Global Constraints

- **Python 인터프리터**: 시스템 Python이 없다. 항상 `ai/training/.venv/Scripts/python.exe`를 쓴다. 이 계획에서 `$PY`로 표기한다. PowerShell/bash 모두 절대경로가 안전하다: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe`
- **`ai/`와 `ai/tracking/`에는 `__init__.py`가 없다.** 이 디렉터리는 패키지가 아니라 `sys.path`에 직접 올라가는 스크립트 디렉터리다. baseline이 `import calibration_utils`(맨 모듈명)를 하기 때문이다. `python -m ai.tracking.xxx`는 **동작하지 않는다.** 진입 스크립트는 `ai/tracking/`에 두고 리포 루트에서 `python ai/tracking/xxx.py`로 실행한다 — Python이 스크립트 디렉터리를 `sys.path[0]`에 넣어준다.
- **base 커밋**: `c84e917` (`origin/develop`). baseline은 **2,447줄**, `--self-test` **53개** 통과. `#317 OUT_OF_ZONE`이 이 base에 이미 머지되어 있어 `ViolationStatus`는 7종(`NONE`/`OBSERVING`/`RESTRICTED_ZONE`/`LINE_CROSS`/`AISLE_BLOCK`/`DOUBLE_PARK`/`OUT_OF_ZONE`)이다.
- **self-test 실행**: `$PY ai/tracking/jetson_vehicle_tracking_baseline.py --self-test` (리포 루트에서). cv2·numpy·ultralytics를 절대 import하지 않는 성질을 유지해야 한다(baseline 모듈 docstring의 "배포 시 주의" 단락).
- **라인 번호를 새로 인용하지 말 것.** 이 base의 커밋 `c21e135 docs(ai): 테스트 docstring의 불안정한 라인 번호 인용 제거`가 그 관례를 확정했다. 코드 주석에는 심볼 이름으로 참조한다. 이 계획이 남긴 라인 번호는 편집 지점을 찾기 위한 힌트일 뿐이며, 어긋나면 심볼 이름으로 찾는다.
- **pytest 실행**: `cd ai/training && $PY -m pytest tests -v` (README `:29`). `tests/conftest.py:9`가 `ai/tracking`을 `sys.path`에 넣으므로 `from replay.video_source import ...`가 conftest 수정 없이 동작한다.
- **좌표계 계약** (계약 스펙 §4): 정규화 좌표 `x = pixel_x / frame_width`, `y = pixel_y / frame_height`, 범위 `0.0 <= v <= 1.0`, 원점 좌상단, y 아래쪽 증가. 기준 프레임은 **fisheye remap 보정을 통과한 뒤**의 프레임. 보정 전 프레임에서 찍으면 아무 에러 없이 최대 133px 어긋난다.
- **`--remap-balance` 고정값 0.5** — 학습 프레임을 만든 `extract_pilot_frames.py`와 같아야 한다. `DEFAULT_REMAP_BALANCE = 0.5`(`:93`).
- **파일럿 영상**: 1920×1080, 30fps, `video1` 3,568프레임/118.9s, `video2` 5,433/181.1s, `video3` 14,712/490.4s.
- **학습 가중치**: `ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt`
- **모든 새 사용자 노출 문자열·주석은 한국어** — baseline 전체 관례.
- **커밋 메시지**: `feat(ai):` / `refactor(ai):` / `test(ai):` 접두어 (기존 git log 관례).
- **`out/`은 커밋하지 않는다.** Task 3에서 `.gitignore`에 추가한다.

## 선행 확인 (완료)

`git fetch origin` 후 확인한 결과:

- **#317 `OUT_OF_ZONE`은 이미 머지됐다** (`b643349`). base를 `f7e524f` → `c84e917`로 올리고 이 계획의 측정치를 전부 재측정했다.
- **#319 `EV_OVERSTAY`는 미머지이며 활발히 개발 중이다** (`origin/feature/ai/319-ev-overstay` 최신 `56e3bb8 fix(ai): dwell_reunification_seconds를 CLI 옵션으로 노출`). `ParkingZone`에 `allowed_minutes`를 추가하고 CLI 인자도 늘리는 중이므로, Task 1과 충돌한다.

**충돌 처리**: Task 1은 `ParkingZone`에 `zone_number`를 추가하고 `zone_id`를 int로 바꾼다. #319는 같은 dataclass에 `allowed_minutes`를 추가한다. 두 변경은 서로 다른 필드라 기계적으로 병합 가능하지만, `_parse_zone`(#319는 `allowed_minutes` 파싱 + 양수 검증을 추가)은 같은 함수 본문을 건드려 충돌한다.

이 계획은 `develop`에 먼저 들어가는 것을 전제로 진행한다. 팀에 알릴 내용: 319 담당자는 이 계획이 머지된 뒤 리베이스하면서 `_parse_zone`의 `allowedMinutes` 파싱을 camelCase로 맞추면 된다 — 이 계획의 `annotate_zones`는 이미 `allowedMinutes`를 쓰고 파서는 그 키를 무시하도록 전방 호환으로 만들어 둔다.

---

## File Structure

| 파일 | 책임 | Task |
| --- | --- | --- |
| `ai/tracking/jetson_vehicle_tracking_baseline.py` (수정) | zones 포맷 이관 + `track_snapshot()` 접근자 | 1, 3 |
| `ai/training/tests/test_zone_format_migration.py` (생성) | 지문 정규화·camelCase 회귀 | 1 |
| `ai/training/tests/test_zone_calibration_provenance.py` (수정) | 기존 픽스처를 새 포맷으로 | 1 |
| `ai/tracking/replay/__init__.py` (생성) | 패키지 마커 (빈 파일) | 2 |
| `ai/tracking/replay/video_source.py` (생성) | `VideoFileFrameSource`, `EndOfVideo` — mp4 → `CapturedFrame`(영상 시간) | 2 |
| `ai/tracking/replay/zone_annotator.py` (생성) | 클릭 좌표 → zones 페이로드 변환·검증 (GUI 없는 순수 로직) | 2 |
| `ai/tracking/annotate_zones.py` (생성) | 진입 스크립트 — cv2 창·마우스 콜백을 `zone_annotator`에 연결 | 2 |
| `ai/training/tests/test_replay_video_source.py` (생성) | `VideoFileFrameSource` 계약 | 2 |
| `ai/training/tests/test_replay_annotate_zones.py` (생성) | `ZoneAnnotator` 계약 + 산출물 왕복 | 2 |
| `ai/tracking/replay/jsonl_publisher.py` (생성) | `JsonlResultPublisher` — 이벤트 → JSONL | 3 |
| `ai/tracking/replay/overlay.py` (생성) | `OverlayWriter` — 프레임 위 렌더링 → mp4 | 3 |
| `ai/tracking/replay_pilot_video.py` (생성) | 진입 스크립트 — 사전 점검 + 리플레이 루프 조립 | 3 |
| `ai/training/tests/test_replay_publisher.py` (생성) | JSONL 결정론 | 3 |
| `ai/training/tests/test_replay_overlay.py` (생성) | 프레임 수·무변경·인코더 실패 | 3 |
| `ai/training/tests/test_replay_determinism.py` (생성) | 2회 실행 바이트 동일 | 3 |
| `ai/tracking/zones_pilot.json` (생성, 손으로 클릭) | 파일럿 영상의 구역 정의 | 2 |
| `.gitignore` (수정) | `out/` 추가 | 3 |

`zone_annotator.py`를 GUI에서 분리하는 이유: cv2 창과 마우스 콜백은 자동 테스트가 불가능하지만, "클릭 좌표 → 정규화·검증 → JSON"은 순수 로직이라 전부 테스트할 수 있다. 진입 스크립트는 이벤트를 받아 넘기는 얇은 껍데기만 남는다.

---

## Task 1: zones 파일 포맷 이관 (계약 스펙 §9 로컬 부분)

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` — 심볼: `ParkingZone`, `ZoneRegistry.__init__`, `ZoneRegistry._parse_zone`, `ZoneRegistry.get`, `ViolationEvent`, `ViolationMonitor.update`(내부 dict 타입 2곳 + 이벤트 생성), `calibration_fingerprint`, `StdoutResultPublisher.publish`, `verify_zone_calibration`, `BaselineLogicTests.make_zone`, 13개 단정문, zones JSON 픽스처 2개
- Create: `ai/training/tests/test_zone_format_migration.py`
- Modify: `ai/training/tests/test_zone_calibration_provenance.py` — `write_zones` 헬퍼

**Interfaces:**
- Consumes: 없음 (첫 태스크)
- Produces:
  - `ParkingZone(zone_id: int, zone_number: str, zone_type: ZoneType, polygon: NormalizedPolygon)`
  - `ZoneRegistry.get(zone_id: int) -> ParkingZone`
  - `ViolationEvent(..., zone_id: int | None, zone_number: str | None, zone_type: ZoneType | None, ...)`
  - `calibration_fingerprint(calibration_path: Path | None, balance: float) -> dict[str, Any]` — 키가 `remap` / `calibrationSha256` / `balance`
  - `normalize_fingerprint(raw: Mapping[str, Any]) -> dict[str, Any]`
  - zones 파일 스키마: 최상위 `calibration`(선택) + `zones[]`, 각 항목이 `zoneId`/`zoneNumber`/`zoneType`/`polygon`

### 커밋 1-A: 지문 camelCase + `normalize_fingerprint`

- [ ] **Step 1: 실패하는 테스트 작성**

Create `ai/training/tests/test_zone_format_migration.py`:

```python
"""zones 파일 포맷 이관(구역 계약 스펙 §9) 회귀 테스트.

지문을 JSON·MySQL DECIMAL을 왕복시키면 dict 통째 비교가 두 군데서 깨진다:
remap=False일 때의 키 개수 차이, 그리고 0.5 vs 0.500000. 그 두 함정을 고정한다.
"""

import json

import pytest
from jetson_vehicle_tracking_baseline import (
    BaselineError,
    calibration_fingerprint,
    normalize_fingerprint,
)


def write_calibration_file(tmp_path, name="camera_calibration.json", fx=260.0):
    path = tmp_path / name
    path.write_text(
        json.dumps({"K": [[fx, 0, 205], [0, fx, 148], [0, 0, 1]], "D": [0, 0, 0, 0], "image_size": [400, 300]}),
        encoding="utf-8",
    )
    return path


def test_fingerprint_uses_wire_format_keys(tmp_path):
    """서버 응답·POST 바디·사이드카가 모두 camelCase를 쓰므로 지문도 같아야 한다."""
    path = write_calibration_file(tmp_path)

    fingerprint = calibration_fingerprint(path, 0.5)

    assert set(fingerprint) == {"remap", "calibrationSha256", "balance"}
    assert fingerprint["remap"] is True
    assert len(fingerprint["calibrationSha256"]) == 16


def test_normalize_treats_absent_and_null_remap_fields_as_equal():
    """calibration_fingerprint는 remap=False면 한 키만 만들지만 서버는 null로 채워 보낸다."""
    local = {"remap": False}
    from_server = {"remap": False, "calibrationSha256": None, "balance": None}

    assert normalize_fingerprint(local) == normalize_fingerprint(from_server)


def test_normalize_treats_decimal_padded_balance_as_equal():
    """MySQL DECIMAL(8,6)을 거치면 0.5가 0.500000으로 돌아온다."""
    a = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5}
    b = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.500000}

    assert normalize_fingerprint(a) == normalize_fingerprint(b)


def test_normalize_is_case_insensitive_for_sha():
    a = {"remap": True, "calibrationSha256": "A1B2C3D4E5F60718", "balance": 0.5}
    b = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5}

    assert normalize_fingerprint(a) == normalize_fingerprint(b)


def test_normalize_keeps_sha_mismatch_distinct():
    a = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5}
    b = {"remap": True, "calibrationSha256": "ffffffffffffffff", "balance": 0.5}

    assert normalize_fingerprint(a) != normalize_fingerprint(b)


def test_normalize_keeps_balance_mismatch_distinct():
    a = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5}
    b = {"remap": True, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 1.0}

    assert normalize_fingerprint(a) != normalize_fingerprint(b)


def test_normalize_rejects_remap_true_without_sha():
    """반쪽짜리 지문은 조용히 통과시키면 안 된다."""
    with pytest.raises(BaselineError):
        normalize_fingerprint({"remap": True, "balance": 0.5})
```

- [ ] **Step 2: 테스트가 실패함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_zone_format_migration.py -v`
Expected: FAIL — `ImportError: cannot import name 'normalize_fingerprint'`

- [ ] **Step 3: `calibration_fingerprint` 키를 와이어 포맷으로 바꾸고 `normalize_fingerprint` 추가**

`calibration_fingerprint`의 `return` 한 줄(`:972`)을 교체:

```python
    return {"remap": True, "calibrationSha256": digest, "balance": round(float(balance), 6)}
```

`calibration_fingerprint` 바로 아래(`_import_calibration_utils` 앞)에 함수를 추가:

```python
def normalize_fingerprint(raw: Mapping[str, Any]) -> dict[str, Any]:
    """서버·캐시·사이드카에서 온 지문을 비교 가능한 정규형으로 바꾼다.

    dict를 통째로 비교하면 두 군데서 깨진다(구역 계약 스펙 §7.2). remap=False일 때
    이 파일은 {"remap": False} 한 키만 만들지만 서버는 나머지를 null로 채워 보내고,
    balance는 MySQL DECIMAL(8,6)을 거치며 0.5가 0.500000으로 돌아온다. 둘 다
    정상 상황인데 불일치로 판정되면 기동이 거부된다.
    """

    if not bool(raw.get("remap", False)):
        return {"remap": False}
    try:
        return {
            "remap": True,
            "calibrationSha256": str(raw["calibrationSha256"]).lower(),
            "balance": round(float(raw["balance"]), 6),
        }
    except (KeyError, TypeError, ValueError) as exc:
        raise BaselineError(f"calibration 지문 형식이 올바르지 않습니다: {raw!r} ({exc})") from exc
```

- [ ] **Step 4: `verify_zone_calibration`을 정규화 비교로 교체**

`verify_zone_calibration`의 `if recorded != expected:` 블록(`:1382`)을 교체:

```python
    if normalize_fingerprint(recorded) != normalize_fingerprint(expected):
        raise BaselineError(
            f"zones 파일의 좌표계가 현재 보정 설정과 다릅니다. zones={recorded}, 현재={expected}. "
            f"같은 --calibration/--remap-balance로 --capture-frame을 다시 실행해 폴리곤을 재작성하세요."
        )
```

- [ ] **Step 5: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_zone_format_migration.py -v`
Expected: 7 passed

- [ ] **Step 6: 기존 provenance 테스트가 깨지지 않았는지 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_zone_calibration_provenance.py -v`
Expected: 9 passed — 이 테스트들은 `calibration_fingerprint`의 출력을 그대로 zones에 넣어 비교하므로 키 이름 변경에 영향받지 않는다. 실패하면 키 이름을 하드코딩한 곳이 있다는 뜻이니 그곳을 고친다.

- [ ] **Step 7: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py ai/training/tests/test_zone_format_migration.py
git commit -m "refactor(ai): calibration 지문을 와이어 포맷으로 통일하고 정규화 비교 도입"
```

### 커밋 1-B: `ParkingZone`/`ZoneRegistry` camelCase + `zone_id` int

- [ ] **Step 8: 실패하는 self-test 작성**

`BaselineLogicTests.test_zone_registry_from_file_parses_valid_json`(`:2374` 근처)을 교체하고 거부 테스트를 추가:

```python
    def test_zone_registry_from_file_parses_wire_format(self) -> None:
        with tempfile.TemporaryDirectory() as tmp_dir:
            path = Path(tmp_dir) / "zones.json"
            path.write_text(
                json.dumps(
                    {
                        "zones": [
                            {
                                "zoneId": 12,
                                "zoneNumber": "GEN-01",
                                "zoneType": "GENERAL",
                                "allowedMinutes": None,
                                "polygon": [[0.0, 0.0], [0.2, 0.0], [0.2, 0.2], [0.0, 0.2]],
                            }
                        ]
                    }
                ),
                encoding="utf-8",
            )
            registry = ZoneRegistry.from_file(path)
        zone = registry.get(12)
        self.assertEqual(zone.zone_type, ZoneType.GENERAL)
        self.assertEqual(zone.zone_number, "GEN-01")
        self.assertIsInstance(zone.zone_id, int)

    def test_zone_registry_from_file_rejects_legacy_snake_case(self) -> None:
        """구 포맷을 조용히 무시하면 빈 레지스트리로 돌아 판정이 전부 없어진다."""
        with tempfile.TemporaryDirectory() as tmp_dir:
            path = Path(tmp_dir) / "zones.json"
            path.write_text(
                json.dumps(
                    {
                        "zones": [
                            {
                                "zone_id": "GEN-01",
                                "zone_type": "GENERAL",
                                "polygon": [[0.0, 0.0], [0.2, 0.0], [0.2, 0.2], [0.0, 0.2]],
                            }
                        ]
                    }
                ),
                encoding="utf-8",
            )
            with self.assertRaises(BaselineError):
                ZoneRegistry.from_file(path)
```

- [ ] **Step 9: 테스트가 실패함을 확인**

Run: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: FAIL — `KeyError: 'zone_id'` 또는 `AttributeError: 'ParkingZone' object has no attribute 'zone_number'`

- [ ] **Step 10: `ParkingZone` 필드 변경**

`ParkingZone`(`:260-267`)을 교체:

```python
@dataclass(frozen=True)
class ParkingZone:
    """설치 시 1회 캘리브레이션으로 등록되는 주차구역 정의 (§5.0).

    zone_id는 백엔드가 발급하는 기계 식별자이고, zone_number는 사람이 읽는
    구역 번호다(구역 계약 스펙 결정 4). 서버로 나가는 페이로드는 zone_id를,
    로그·오버레이는 zone_number를 쓴다.
    """

    zone_id: int
    zone_number: str
    zone_type: ZoneType
    polygon: NormalizedPolygon
```

`allowed_minutes`는 넣지 않는다 — #319가 추가하며, 파서는 `allowedMinutes` 키를 무시해 전방 호환을 유지한다.

- [ ] **Step 11: `ZoneRegistry` 키 타입과 파서 교체**

`ZoneRegistry.__init__`(`:273`):

```python
        self._zones: dict[int, ParkingZone] = {zone.zone_id: zone for zone in zones}
```

`ZoneRegistry._parse_zone`(`:290-298`)을 교체:

```python
    @staticmethod
    def _parse_zone(item: Mapping[str, Any]) -> ParkingZone:
        try:
            zone_id = int(item["zoneId"])
            zone_number = str(item["zoneNumber"])
            zone_type = ZoneType(item["zoneType"])
            points = tuple((float(x), float(y)) for x, y in item["polygon"])
        except (KeyError, ValueError, TypeError) as exc:
            raise BaselineError(f"구역 정의 항목이 올바르지 않습니다: {item!r} ({exc})") from exc
        return ParkingZone(
            zone_id=zone_id,
            zone_number=zone_number,
            zone_type=zone_type,
            polygon=NormalizedPolygon(points),
        )
```

`ZoneRegistry.get`(`:305`):

```python
    def get(self, zone_id: int) -> ParkingZone:
```

- [ ] **Step 12: 내부 dict 타입 주석을 int로 (기계적)**

`ViolationMonitor.update` 안의 두 지역변수(`:799`, `:815`) 타입 주석만 바꾼다. 로직은 그대로다.

```python
        best_claimant_by_zone_id: dict[int, tuple[int, float]] = {}
```

`pending_home_zone_ids`(`:815`)는 set comprehension이므로 대입부에 타입만 붙인다. 값은 `zone.zone_id`라 이미 int다.

```python
        pending_home_zone_ids: set[int] = {
```

- [ ] **Step 13: 테스트 헬퍼가 `zone_id`를 자동 발급하도록 변경**

`BaselineLogicTests.make_zone`(`:1439-1441`)을 교체. **53개 호출 지점(`self.make_zone("GEN-01", ...)`)은 손대지 않는다** — 첫 인자가 이제 `zone_number`로 해석되기 때문이다.

```python
    _ZONE_IDS: dict[str, int] = {}

    @classmethod
    def make_zone(
        cls, zone_number: str, zone_type: ZoneType, points: Sequence[tuple[float, float]]
    ) -> ParkingZone:
        """테스트용 구역 하나. zone_id는 zone_number당 하나로 안정적으로 발급한다.

        같은 zone_number면 항상 같은 zone_id가 나와야 한다 — 테스트가 여러
        레지스트리를 만들어도 구역 동일성이 유지되어야 하기 때문이다.
        """

        zone_id = cls._ZONE_IDS.setdefault(zone_number, len(cls._ZONE_IDS) + 1)
        return ParkingZone(
            zone_id=zone_id,
            zone_number=zone_number,
            zone_type=zone_type,
            polygon=NormalizedPolygon(tuple(points)),
        )
```

- [ ] **Step 14: 13개 단정문을 `zone_number`로 변경**

아래 13곳의 `.zone_id`를 `.zone_number`로 바꾼다. 비교 대상 문자열은 그대로 둔다.

가장 확실한 방법은 `grep -n "zone_id, \"" ai/tracking/jetson_vehicle_tracking_baseline.py`로 문자열과 비교하는 단정문만 뽑는 것이다. base `c84e917` 기준 13곳:

| 힌트 | 현재 |
| --- | --- |
| `:1487` | `self.assertEqual(zone_hit.zone_id, "DIS-01")` |
| `:1570` | `self.assertEqual(zone.zone_id, "GEN-02")` |
| `:1595` | `self.assertIn(events_at_min_dwell[0].zone_id, ("GEN-01", "GEN-02"))` |
| `:1606` | `self.assertEqual(zone_hit.zone_id, "AISLE-01")` |
| `:1615` | `self.assertEqual(home.zone.zone_id, "GEN-01")` |
| `:1646` | `self.assertEqual(zone.zone_id, "GEN-01")` |
| `:1655` | `self.assertEqual(zone.zone_id, "GEN-01")` |
| `:1664` | `self.assertEqual(zone.zone_id, "GEN-01")` |
| `:1704` | `self.assertEqual(events[0].zone_id, "GEN-B")` |
| `:1743` | `self.assertEqual(events_after_victim_settles[0].zone_id, "GEN-B")` |
| `:1772` | `self.assertEqual(events[0].zone_id, "GEN-MOTO")` |
| `:1865` | `self.assertEqual(events[0].zone_id, "GEN-B")` |
| `:1892` | `self.assertEqual(events[0].zone_id, "GEN-A")` |

`:1615`는 `ZoneOverlap.zone`(= `ParkingZone`)의 필드이고 나머지는 `ViolationEvent`의 필드다. 둘 다 Step 15에서 `zone_number`를 갖게 된다.

**변경하지 않을 것**: `:1948`의 `self.assertIsNone(events_second[0].zone_id)`. `OUT_OF_ZONE`은 매핑되는 구역이 없어 `zone_id`가 None인 것을 확인하는 단정이고, 타입이 `int | None`으로 바뀌어도 그대로 유효하다.

- [ ] **Step 15: `ViolationEvent`에 `zone_number` 추가**

`ViolationEvent`의 필드 목록(`:513-522` 근처)에서 `zone_id` 타입을 바꾸고 `zone_number`를 추가한다. `to_jsonable`이 `dataclasses.fields`를 순회하므로 필드 순서가 JSON 키 순서에 영향을 주지만, `JsonlResultPublisher`는 `sort_keys=True`를 쓰므로 무관하다.

`ViolationEvent`의 docstring에 `OUT_OF_ZONE`은 `zone_id`가 None이라는 설명이 이미 있다 — `zone_number`도 같이 None이 된다는 점을 그 문장에 덧붙인다.

```python
    track_id: int
    plate_number: str | None
    status: ViolationStatus
    zone_id: int | None
    zone_number: str | None
    zone_type: ZoneType | None
    overlap_ratio: float
    dwell_seconds: float
```

`ViolationMonitor.update`의 `ViolationEvent(...)` 생성부(`:873`)에 한 줄 추가:

```python
                        zone_id=zone.zone_id if zone else None,
                        zone_number=zone.zone_number if zone else None,
```

`StdoutResultPublisher.publish`(`:1194`)가 사람이 읽는 라벨을 쓰도록 변경:

```python
            zone = event.zone_number or "-"
```

- [ ] **Step 16: self-test가 전부 통과함을 확인**

Run: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: `"tests_run": 54, "status": "SUCCESS"` — 기존 53개 + 신규 거부 테스트 1개(기존 파싱 테스트는 교체됨). **53개 중 하나라도 실패하면 이관이 판정 동작을 바꾼 것이므로 멈추고 원인을 찾는다.**

- [ ] **Step 17: pytest 픽스처를 새 포맷으로 이관**

`ai/training/tests/test_zone_calibration_provenance.py`의 `write_zones` 헬퍼를 교체:

```python
def write_zones(tmp_path, calibration_block=None):
    payload = {
        "zones": [
            {
                "zoneId": 1,
                "zoneNumber": "GEN-01",
                "zoneType": "GENERAL",
                "polygon": [[0, 0], [0.2, 0], [0.2, 0.2], [0, 0.2]],
            }
        ]
    }
    if calibration_block is not None:
        payload["calibration"] = calibration_block
    path = tmp_path / "zones.json"
    path.write_text(json.dumps(payload), encoding="utf-8")
    return path
```

- [ ] **Step 18: pytest 전체가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests -v`
Expected: 기존 전부 + 신규 7개 통과

- [ ] **Step 19: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py ai/training/tests/test_zone_calibration_provenance.py
git commit -m "refactor(ai): zones 파일 포맷을 백엔드 계약(camelCase, zoneId int)으로 이관"
```

---

## Task 2: 영상 프레임 소스 + 구역 정의 도구

**Files:**
- Create: `ai/tracking/replay/__init__.py`, `ai/tracking/replay/video_source.py`, `ai/tracking/replay/zone_annotator.py`, `ai/tracking/annotate_zones.py`
- Create: `ai/training/tests/test_replay_video_source.py`, `ai/training/tests/test_replay_annotate_zones.py`
- Create: `ai/tracking/zones_pilot.json` (Step 14에서 손으로 클릭해 생성)

**Interfaces:**
- Consumes (Task 1): `ParkingZone(zone_id: int, zone_number: str, zone_type, polygon)`, `ZoneRegistry.from_file(path)`, `calibration_fingerprint(path, balance) -> dict`, `verify_zone_calibration(args)`, `BaselineError`, `CapturedFrame(frame_id, captured_at, image)`, `RemapFrameSource(inner=..., calibration_path=..., balance=...)`, `ZoneType`
- Produces:
  - `EndOfVideo(BaselineError)` — 예외
  - `VideoFileFrameSource(path: Path, t0: datetime = EPOCH, start_seconds: float = 0.0, end_seconds: float | None = None)` with `open()` / `capture() -> CapturedFrame` / `close()` / property `fps: float` / property `frame_size: tuple[int, int]` / property `duration_seconds: float`
  - `ZoneAnnotator(frame_width: int, frame_height: int, camera_code: str, calibration: dict)` with `add_point(px, py)` / `undo_point()` / `commit(zone_type: ZoneType, zone_number: str, allowed_minutes: float | None) -> None` / `undo_zone()` / `payload() -> dict` / property `pending_points` / property `zones`
  - `EPOCH: datetime` — `datetime(1970, 1, 1, tzinfo=timezone.utc)`

### 커밋 2-A: `VideoFileFrameSource`

- [ ] **Step 1: 패키지 마커 생성**

Create `ai/tracking/replay/__init__.py`:

```python
"""녹화 영상 리플레이 검증 도구.

Jetson 런타임에는 필요 없는 개발·검증 전용 모듈이다. baseline의 FrameSource /
ResultPublisher Protocol 뒤에 끼워 판정 로직을 건드리지 않고 동작을 관찰한다.
"""
```

- [ ] **Step 2: 실패하는 테스트 작성**

Create `ai/training/tests/test_replay_video_source.py`:

```python
"""VideoFileFrameSource 계약 테스트.

핵심은 captured_at이 벽시계가 아니라 영상 시간이라는 것이다. ViolationMonitor가
시간을 전부 captured_at에서 가져오므로, 이 값이 결정론적이면 판정 전체가
결정론적으로 재현된다.
"""

from datetime import datetime, timedelta, timezone

import cv2
import numpy as np
import pytest
from jetson_vehicle_tracking_baseline import BaselineError
from replay.video_source import EPOCH, EndOfVideo, VideoFileFrameSource


def write_video(path, frames=10, fps=30.0, width=64, height=48):
    """지정한 프레임 수의 합성 mp4를 만든다. i번째 프레임은 밝기 i*20으로 채운다."""
    writer = cv2.VideoWriter(str(path), cv2.VideoWriter_fourcc(*"mp4v"), fps, (width, height))
    assert writer.isOpened(), "테스트용 mp4 인코더를 열 수 없습니다"
    for i in range(frames):
        writer.write(np.full((height, width, 3), (i * 20) % 256, dtype=np.uint8))
    writer.release()
    return path


def test_captured_at_follows_video_time(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=5, fps=30.0)
    source = VideoFileFrameSource(path=path)
    source.open()
    try:
        stamps = [source.capture().captured_at for _ in range(5)]
    finally:
        source.close()

    assert stamps == [EPOCH + timedelta(seconds=i / 30.0) for i in range(5)]


def test_t0_shifts_all_timestamps(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=3, fps=30.0)
    t0 = datetime(2026, 7, 30, 12, 0, 0, tzinfo=timezone.utc)
    source = VideoFileFrameSource(path=path, t0=t0)
    source.open()
    try:
        stamps = [source.capture().captured_at for _ in range(3)]
    finally:
        source.close()

    assert stamps == [t0 + timedelta(seconds=i / 30.0) for i in range(3)]


def test_frame_id_starts_at_one_and_increases(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=4)
    source = VideoFileFrameSource(path=path)
    source.open()
    try:
        ids = [source.capture().frame_id for _ in range(4)]
    finally:
        source.close()

    assert ids == [1, 2, 3, 4]


def test_raises_end_of_video_when_exhausted_and_stays_exhausted(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=2)
    source = VideoFileFrameSource(path=path)
    source.open()
    try:
        source.capture()
        source.capture()
        with pytest.raises(EndOfVideo):
            source.capture()
        with pytest.raises(EndOfVideo):
            source.capture()
    finally:
        source.close()


def test_image_is_rgb_uint8_with_video_shape(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=1, width=64, height=48)
    source = VideoFileFrameSource(path=path)
    source.open()
    try:
        image = source.capture().image
    finally:
        source.close()

    assert image.shape == (48, 64, 3)
    assert image.dtype == np.uint8


def test_start_and_end_seconds_slice_the_video(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=30, fps=30.0)
    source = VideoFileFrameSource(path=path, start_seconds=0.1, end_seconds=0.2)
    source.open()
    try:
        stamps = []
        while True:
            try:
                stamps.append(source.capture().captured_at)
            except EndOfVideo:
                break
    finally:
        source.close()

    # 0.1s(=3프레임)부터 0.2s(=6프레임) 직전까지 → 프레임 인덱스 3,4,5
    assert stamps == [EPOCH + timedelta(seconds=i / 30.0) for i in (3, 4, 5)]


def test_exposes_fps_size_and_duration(tmp_path):
    """replay 스크립트가 오버레이 인코더 설정과 dwell 경고 판단에 쓴다."""
    path = write_video(tmp_path / "v.mp4", frames=60, fps=30.0, width=64, height=48)
    source = VideoFileFrameSource(path=path)
    source.open()
    try:
        assert source.fps == 30.0
        assert source.frame_size == (64, 48)
        assert source.duration_seconds == pytest.approx(2.0)
    finally:
        source.close()


def test_missing_file_raises_baseline_error(tmp_path):
    source = VideoFileFrameSource(path=tmp_path / "nope.mp4")
    with pytest.raises(BaselineError):
        source.open()


def test_capture_before_open_raises(tmp_path):
    path = write_video(tmp_path / "v.mp4", frames=1)
    source = VideoFileFrameSource(path=path)
    with pytest.raises(BaselineError):
        source.capture()
```

- [ ] **Step 3: 테스트가 실패함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_video_source.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'replay.video_source'`

- [ ] **Step 4: 구현**

Create `ai/tracking/replay/video_source.py`:

```python
"""녹화된 영상 파일을 baseline의 FrameSource로 공급한다."""

from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime, timedelta, timezone
import math
from pathlib import Path
from typing import Any

from jetson_vehicle_tracking_baseline import BaselineError, CapturedFrame, _import_cv2

# 영상 시간의 기준점. 고정값이라 같은 영상·같은 설정이면 항상 같은 타임스탬프가 나온다.
EPOCH = datetime(1970, 1, 1, tzinfo=timezone.utc)


class EndOfVideo(BaselineError):
    """영상의 프레임이 모두 소진되었음을 알린다. 정상 종료 신호다."""


@dataclass
class VideoFileFrameSource:
    """mp4를 프레임 단위로 읽어 영상 시간이 찍힌 CapturedFrame을 만든다.

    captured_at을 벽시계(datetime.now)가 아니라 `t0 + frame_index / fps`로 찍는 것이
    이 클래스의 존재 이유다. ViolationMonitor는 정차 시간·유예 시간을 전부
    captured_at에서 계산하므로, 이 값이 영상 시간이면 10분짜리 정차 시나리오를
    실시간을 기다리지 않고 검증할 수 있고, 같은 입력에 항상 같은 판정이 나온다.
    """

    path: Path
    t0: datetime = EPOCH
    start_seconds: float = 0.0
    end_seconds: float | None = None
    _capture: Any | None = field(default=None, init=False, repr=False)
    _fps: float = field(default=0.0, init=False, repr=False)
    _frame_size: tuple[int, int] = field(default=(0, 0), init=False, repr=False)
    _frame_count: int = field(default=0, init=False, repr=False)
    _next_index: int = field(default=0, init=False, repr=False)
    _next_frame_id: int = field(default=1, init=False, repr=False)
    _exhausted: bool = field(default=False, init=False, repr=False)

    @property
    def fps(self) -> float:
        """영상의 초당 프레임 수. open() 이후에만 유효하다."""

        return self._fps

    @property
    def frame_size(self) -> tuple[int, int]:
        """(width, height). open() 이후에만 유효하다."""

        return self._frame_size

    @property
    def duration_seconds(self) -> float:
        """영상 전체 길이(초). end_seconds로 자른 구간이 아니라 원본 길이다."""

        return self._frame_count / self._fps if self._fps else 0.0

    def open(self) -> None:
        """영상을 열고 fps·해상도를 읽는다. start_seconds 지점으로 이동한다."""

        if self._capture is not None:
            return
        if not self.path.exists():
            raise BaselineError(f"영상 파일이 없습니다: {self.path}")
        cv2 = _import_cv2()
        capture = cv2.VideoCapture(str(self.path))
        if not capture.isOpened():
            capture.release()
            raise BaselineError(f"영상 파일을 열 수 없습니다: {self.path}")
        fps = float(capture.get(cv2.CAP_PROP_FPS))
        if not math.isfinite(fps) or fps <= 0.0:
            capture.release()
            # fps를 모르면 captured_at을 만들 수 없고, 그러면 정차 시간 판정 전체가
            # 무의미해진다. 임의값으로 진행하면 조용히 틀린 결과가 나온다.
            raise BaselineError(f"영상의 fps를 읽을 수 없습니다(fps={fps}): {self.path}")
        self._fps = fps
        self._frame_size = (
            int(capture.get(cv2.CAP_PROP_FRAME_WIDTH)),
            int(capture.get(cv2.CAP_PROP_FRAME_HEIGHT)),
        )
        self._frame_count = int(capture.get(cv2.CAP_PROP_FRAME_COUNT))
        self._next_index = max(0, int(self.start_seconds * fps))
        if self._next_index:
            capture.set(cv2.CAP_PROP_POS_FRAMES, self._next_index)
        self._capture = capture

    def capture(self) -> CapturedFrame:
        """다음 프레임을 RGB로 반환한다. 소진되면 EndOfVideo를 던진다."""

        if self._capture is None:
            raise BaselineError("영상이 초기화되지 않았습니다. open()을 먼저 호출하세요.")
        if self._exhausted:
            raise EndOfVideo(f"영상의 프레임이 소진되었습니다: {self.path}")
        if self.end_seconds is not None and self._next_index >= self.end_seconds * self._fps:
            self._exhausted = True
            raise EndOfVideo(f"end_seconds({self.end_seconds}s)에 도달했습니다: {self.path}")
        cv2 = _import_cv2()
        ok, frame_bgr = self._capture.read()
        if not ok or frame_bgr is None:
            self._exhausted = True
            raise EndOfVideo(f"영상의 프레임이 소진되었습니다: {self.path}")
        image = cv2.cvtColor(frame_bgr, cv2.COLOR_BGR2RGB)
        frame = CapturedFrame(
            frame_id=self._next_frame_id,
            captured_at=self.t0 + timedelta(seconds=self._next_index / self._fps),
            image=image,
        )
        self._next_index += 1
        self._next_frame_id += 1
        return frame

    def close(self) -> None:
        """영상 핸들을 해제한다."""

        capture, self._capture = self._capture, None
        if capture is not None:
            capture.release()
```

- [ ] **Step 5: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_video_source.py -v`
Expected: 9 passed

- [ ] **Step 6: 실제 파일럿 영상으로 손으로 확인**

Run:
```bash
C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -c "
import sys; sys.path.insert(0, 'ai/tracking')
from pathlib import Path
from replay.video_source import VideoFileFrameSource
s = VideoFileFrameSource(path=Path('docs/video/video1.mp4'))
s.open()
print('fps', s.fps, 'size', s.frame_size)
f = s.capture(); print(f.frame_id, f.captured_at, f.image.shape, f.image.dtype)
s.close()
"
```
Expected: `fps 30.0 size (1920, 1080)` / `1 1970-01-01 00:00:00+00:00 (1080, 1920, 3) uint8`

- [ ] **Step 7: 커밋**

```bash
git add ai/tracking/replay/__init__.py ai/tracking/replay/video_source.py ai/training/tests/test_replay_video_source.py
git commit -m "feat(ai): 녹화 영상을 영상 시간으로 공급하는 VideoFileFrameSource 추가"
```

### 커밋 2-B: `ZoneAnnotator`

- [ ] **Step 8: 실패하는 테스트 작성**

Create `ai/training/tests/test_replay_annotate_zones.py`:

```python
"""ZoneAnnotator 계약 테스트.

cv2 창·마우스 콜백은 자동 테스트가 불가능하지만, "클릭 좌표 → 정규화 → 검증 →
JSON"은 순수 로직이라 전부 고정할 수 있다. 산출물이 ZoneRegistry로 다시 읽히고
verify_zone_calibration을 통과하는지가 이 도구의 최종 계약이다.
"""

import argparse
import json

import pytest
from jetson_vehicle_tracking_baseline import (
    BaselineError,
    ZoneRegistry,
    ZoneType,
    calibration_fingerprint,
    verify_zone_calibration,
)
from replay.zone_annotator import ZoneAnnotator

SQUARE = [(0, 0), (192, 0), (192, 108), (0, 108)]  # 1920x1080에서 10% 정사각형


def write_calibration_file(tmp_path, fx=260.0):
    path = tmp_path / "camera_calibration.json"
    path.write_text(
        json.dumps({"K": [[fx, 0, 205], [0, fx, 148], [0, 0, 1]], "D": [0, 0, 0, 0], "image_size": [400, 300]}),
        encoding="utf-8",
    )
    return path


def make_annotator(calibration_path, balance=0.5):
    return ZoneAnnotator(
        frame_width=1920,
        frame_height=1080,
        camera_code="PILOT-VIDEO",
        calibration=calibration_fingerprint(calibration_path, balance),
    )


def click_zone(annotator, points, zone_type, zone_number, allowed_minutes=None):
    for px, py in points:
        annotator.add_point(px, py)
    annotator.commit(zone_type=zone_type, zone_number=zone_number, allowed_minutes=allowed_minutes)


def test_points_are_normalized_by_frame_size(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")

    polygon = annotator.payload()["zones"][0]["polygon"]

    assert polygon == [[0.0, 0.0], [0.1, 0.0], [0.1, 0.1], [0.0, 0.1]]


def test_zone_ids_are_assigned_from_one_and_marked_local(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")
    click_zone(annotator, SQUARE, ZoneType.AISLE, "AISLE-01")

    payload = annotator.payload()

    assert payload["source"] == "local"
    assert [z["zoneId"] for z in payload["zones"]] == [1, 2]


def test_payload_round_trips_through_zone_registry(tmp_path):
    calibration = write_calibration_file(tmp_path)
    annotator = make_annotator(calibration)
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")
    path = tmp_path / "zones.json"
    path.write_text(json.dumps(annotator.payload()), encoding="utf-8")

    registry = ZoneRegistry.from_file(path)

    assert registry.get(1).zone_number == "GEN-01"
    assert registry.get(1).zone_type == ZoneType.GENERAL


def test_payload_passes_calibration_verification(tmp_path):
    calibration = write_calibration_file(tmp_path)
    annotator = make_annotator(calibration, balance=0.5)
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")
    path = tmp_path / "zones.json"
    path.write_text(json.dumps(annotator.payload()), encoding="utf-8")

    verify_zone_calibration(
        argparse.Namespace(zones_file=path, calibration=calibration, remap_balance=0.5)
    )  # 예외 없이 통과해야 한다


def test_payload_rejected_when_verified_with_different_balance(tmp_path):
    """지문이 실제로 작동하는지 — 다른 balance로 검증하면 막혀야 한다."""
    calibration = write_calibration_file(tmp_path)
    annotator = make_annotator(calibration, balance=0.5)
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")
    path = tmp_path / "zones.json"
    path.write_text(json.dumps(annotator.payload()), encoding="utf-8")

    with pytest.raises(BaselineError):
        verify_zone_calibration(
            argparse.Namespace(zones_file=path, calibration=calibration, remap_balance=1.0)
        )


def test_commit_rejects_polygon_with_two_points(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    annotator.add_point(0, 0)
    annotator.add_point(100, 0)

    with pytest.raises(BaselineError):
        annotator.commit(zone_type=ZoneType.GENERAL, zone_number="GEN-01", allowed_minutes=None)


def test_commit_rejects_duplicate_zone_number(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")

    with pytest.raises(BaselineError):
        click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")


def test_commit_requires_allowed_minutes_for_ev_zones(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))

    with pytest.raises(BaselineError):
        click_zone(annotator, SQUARE, ZoneType.EV_FAST, "EV-01", allowed_minutes=None)


def test_commit_rejects_allowed_minutes_for_aisle(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))

    with pytest.raises(BaselineError):
        click_zone(annotator, SQUARE, ZoneType.AISLE, "AISLE-01", allowed_minutes=120)


def test_ev_zone_keeps_allowed_minutes_in_payload(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    click_zone(annotator, SQUARE, ZoneType.EV_FAST, "EV-01", allowed_minutes=120)

    assert annotator.payload()["zones"][0]["allowedMinutes"] == 120

def test_payload_rejects_empty_zone_list(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))

    with pytest.raises(BaselineError):
        annotator.payload()


def test_undo_point_removes_last_pending_point(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    annotator.add_point(0, 0)
    annotator.add_point(100, 0)
    annotator.undo_point()

    assert annotator.pending_points == [(0, 0)]


def test_undo_zone_removes_last_committed_zone_and_frees_its_number(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")
    annotator.undo_zone()

    assert annotator.zones == []
    click_zone(annotator, SQUARE, ZoneType.GENERAL, "GEN-01")  # 번호를 다시 쓸 수 있어야 한다
    assert annotator.payload()["zones"][0]["zoneId"] == 1


def test_add_point_rejects_coordinate_outside_frame(tmp_path):
    annotator = make_annotator(write_calibration_file(tmp_path))

    with pytest.raises(BaselineError):
        annotator.add_point(1920, 0)
```

- [ ] **Step 9: 테스트가 실패함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_annotate_zones.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'replay.zone_annotator'`

- [ ] **Step 10: 구현**

Create `ai/tracking/replay/zone_annotator.py`:

```python
"""클릭 좌표를 검증된 zones 페이로드로 바꾸는 순수 로직.

cv2 창·마우스 콜백은 annotate_zones.py에 두고 여기는 GUI를 모른다. 그래서
좌표 정규화와 계약 검증 전체를 자동 테스트로 고정할 수 있다.
"""

from __future__ import annotations

from typing import Any

from jetson_vehicle_tracking_baseline import (
    IGNORED_ZONE_TYPES_FOR_PARKING,
    BaselineError,
    ZoneType,
)

# 허용 점유 시간이 필수인 구역 (구역 계약 스펙 §5.3, FR-EV-009).
_ALLOWED_MINUTES_REQUIRED = frozenset({ZoneType.EV_FAST, ZoneType.EV_SLOW})
# 차를 세우는 칸이 아니라 판정용 참조 도형이라 허용 시간 개념이 없다.
_ALLOWED_MINUTES_FORBIDDEN = frozenset({ZoneType.AISLE}) | IGNORED_ZONE_TYPES_FOR_PARKING


class ZoneAnnotator:
    """폴리곤 클릭을 모아 zones 페이로드를 만든다.

    zoneId는 백엔드가 발급하는 값이지만 아직 POST를 한 적이 없는 로컬 파일에는
    발급처가 없다. 그래서 1부터 순번으로 붙이고 payload에 source="local"을 넣어
    서버 발급이 아님을 표시한다(설계 문서 §2.4(a)).
    """

    def __init__(
        self, *, frame_width: int, frame_height: int, camera_code: str, calibration: dict[str, Any]
    ) -> None:
        if frame_width <= 0 or frame_height <= 0:
            raise BaselineError(f"프레임 크기가 올바르지 않습니다: {frame_width}x{frame_height}")
        self._frame_width = frame_width
        self._frame_height = frame_height
        self._camera_code = camera_code
        self._calibration = calibration
        self._pending: list[tuple[int, int]] = []
        self._zones: list[dict[str, Any]] = []

    @property
    def pending_points(self) -> list[tuple[int, int]]:
        """아직 확정하지 않은 폴리곤의 픽셀 좌표들."""

        return list(self._pending)

    @property
    def zones(self) -> list[dict[str, Any]]:
        """확정된 구역들."""

        return list(self._zones)

    def add_point(self, px: int, py: int) -> None:
        """폴리곤 정점을 픽셀 좌표로 추가한다."""

        if not (0 <= px < self._frame_width and 0 <= py < self._frame_height):
            raise BaselineError(
                f"클릭 좌표가 프레임 밖입니다: ({px}, {py}), 프레임 {self._frame_width}x{self._frame_height}"
            )
        self._pending.append((int(px), int(py)))

    def undo_point(self) -> None:
        """마지막 정점을 취소한다. 정점이 없으면 아무 일도 하지 않는다."""

        if self._pending:
            self._pending.pop()

    def undo_zone(self) -> None:
        """마지막으로 확정한 구역을 취소한다. zone_number를 다시 쓸 수 있게 된다."""

        if self._zones:
            self._zones.pop()

    def commit(
        self, *, zone_type: ZoneType, zone_number: str, allowed_minutes: float | None
    ) -> None:
        """현재 폴리곤을 구역으로 확정한다.

        파일을 쓰고 나서 실패하면 클릭 작업이 날아가므로 여기서 전부 막는다.
        """

        if len(self._pending) < 3:
            raise BaselineError(f"폴리곤은 정점이 3개 이상이어야 합니다(현재 {len(self._pending)}개).")
        zone_number = zone_number.strip()
        if not zone_number:
            raise BaselineError("zone_number가 비어 있습니다.")
        if any(zone["zoneNumber"] == zone_number for zone in self._zones):
            # 계약 스펙 §6.1에서 zone_number는 전역 UNIQUE이고, ZoneRegistry는
            # 계약 스펙 §6.1에서 zone_number는 전역 UNIQUE다. 중복이면 시드
            # POST가 409로 거부하고, 그 전에도 오버레이·로그의 구역 라벨이
            # 어느 구역인지 가리키지 못한다.
            raise BaselineError(f"이미 사용한 zone_number입니다: {zone_number}")
        if zone_type in _ALLOWED_MINUTES_REQUIRED and allowed_minutes is None:
            raise BaselineError(f"{zone_type.value} 구역은 allowed_minutes가 필수입니다.")
        if zone_type in _ALLOWED_MINUTES_FORBIDDEN and allowed_minutes is not None:
            raise BaselineError(f"{zone_type.value} 구역에는 allowed_minutes를 지정할 수 없습니다.")
        if allowed_minutes is not None and allowed_minutes <= 0:
            raise BaselineError(f"allowed_minutes는 양수여야 합니다: {allowed_minutes}")

        self._zones.append(
            {
                "zoneId": len(self._zones) + 1,
                "zoneNumber": zone_number,
                "zoneType": zone_type.value,
                "allowedMinutes": allowed_minutes,
                "polygon": [
                    [round(px / self._frame_width, 6), round(py / self._frame_height, 6)]
                    for px, py in self._pending
                ],
            }
        )
        self._pending.clear()

    def payload(self) -> dict[str, Any]:
        """ZoneRegistry.from_file이 읽는 형태로 직렬화한다."""

        if not self._zones:
            # ZoneRegistry.from_file이 빈 목록을 거부하므로 여기서 먼저 막는다.
            raise BaselineError("확정된 구역이 없습니다. 최소 하나는 찍어야 합니다.")
        return {
            "source": "local",
            "cameraCode": self._camera_code,
            "calibration": self._calibration,
            "zones": [dict(zone) for zone in self._zones],
        }
```

- [ ] **Step 11: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_annotate_zones.py -v`
Expected: 14 passed

- [ ] **Step 12: 진입 스크립트 작성**

Create `ai/tracking/annotate_zones.py`:

```python
#!/usr/bin/env python3
"""보정된 프레임에서 마우스로 주차구역 폴리곤을 찍어 zones 파일을 만든다.

구역 계약 스펙 §12 한계 3("폴리곤 좌표 찍기는 수동이다")을 대체한다. 프레임을
VideoFileFrameSource + RemapFrameSource로 뽑기 때문에 리플레이·추론과 좌표계가
구조적으로 일치한다 — 보정 전 프레임에서 찍으면 아무 에러 없이 최대 133px
어긋난다(계약 스펙 §4).

리포 루트에서 실행한다:
    python ai/tracking/annotate_zones.py --video docs/video/video1.mp4 \
        --frame-seconds 5 --calibration ai/tracking/camera_calibration.json \
        --out ai/tracking/zones_pilot.json
"""

from __future__ import annotations

import argparse
import json
import logging
from pathlib import Path
import sys

from jetson_vehicle_tracking_baseline import (
    DEFAULT_REMAP_BALANCE,
    BaselineError,
    RemapFrameSource,
    ZoneRegistry,
    ZoneType,
    _import_cv2,
    calibration_fingerprint,
    verify_zone_calibration,
)
from replay.video_source import VideoFileFrameSource
from replay.zone_annotator import ZoneAnnotator

LOGGER = logging.getLogger("annotate_zones")

# 숫자키 → 구역 종류. 확정 시 프롬프트에 표시된다.
_TYPE_KEYS = {
    "1": ZoneType.GENERAL,
    "2": ZoneType.DISABLED,
    "3": ZoneType.EV_FAST,
    "4": ZoneType.EV_SLOW,
    "5": ZoneType.AISLE,
    "6": ZoneType.ENTRY_EXIT,
}

_ZONE_COLORS = {
    ZoneType.GENERAL: (0, 200, 0),
    ZoneType.DISABLED: (0, 128, 255),
    ZoneType.EV_FAST: (255, 128, 0),
    ZoneType.EV_SLOW: (255, 200, 0),
    ZoneType.AISLE: (128, 128, 128),
    ZoneType.ENTRY_EXIT: (200, 0, 200),
}


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--video", type=Path, required=True, help="폴리곤을 찍을 기준 영상.")
    parser.add_argument(
        "--frame-seconds",
        type=float,
        default=0.0,
        help="기준 프레임의 영상 내 시각(초). 차량이 구역을 가리지 않는 시점을 고른다.",
    )
    parser.add_argument("--calibration", type=Path, default=None, help="camera_calibration.json 경로.")
    parser.add_argument(
        "--remap-balance",
        type=float,
        default=DEFAULT_REMAP_BALANCE,
        help="학습 데이터 생성 시 쓴 값과 같아야 한다.",
    )
    parser.add_argument("--camera-code", default="PILOT-VIDEO", help="이 좌표계를 식별하는 카메라 코드.")
    parser.add_argument("--out", type=Path, required=True, help="생성할 zones 파일 경로.")
    return parser


def grab_reference_frame(args: argparse.Namespace):
    """리플레이와 같은 코드 경로로 보정된 기준 프레임 한 장을 얻는다."""

    inner = VideoFileFrameSource(path=args.video, start_seconds=args.frame_seconds)
    source = (
        RemapFrameSource(
            inner=inner, calibration_path=str(args.calibration), balance=args.remap_balance
        )
        if args.calibration is not None
        else inner
    )
    source.open()
    try:
        return source.capture()
    finally:
        source.close()


def draw(image, annotator: ZoneAnnotator, cv2):
    """확정된 구역과 진행 중인 폴리곤을 프레임 복사본에 그린다."""

    import numpy as np

    canvas = cv2.cvtColor(image, cv2.COLOR_RGB2BGR).copy()
    height, width = canvas.shape[:2]
    for zone in annotator.zones:
        color = _ZONE_COLORS[ZoneType(zone["zoneType"])]
        points = np.array(
            [[int(x * width), int(y * height)] for x, y in zone["polygon"]], dtype=np.int32
        )
        cv2.polylines(canvas, [points], isClosed=True, color=color, thickness=2)
        cv2.putText(
            canvas, zone["zoneNumber"], tuple(points[0]),
            cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2,
        )
    for index, (px, py) in enumerate(annotator.pending_points):
        cv2.circle(canvas, (px, py), 4, (255, 255, 255), -1)
        if index:
            previous = annotator.pending_points[index - 1]
            cv2.line(canvas, previous, (px, py), (255, 255, 255), 1)
    cv2.putText(
        canvas,
        "L-click=point  R-click=undo point  Enter=commit  u=undo zone  s=save  Esc=quit",
        (10, 24), cv2.FONT_HERSHEY_SIMPLEX, 0.55, (255, 255, 255), 1,
    )
    return canvas


def prompt_zone(annotator: ZoneAnnotator) -> None:
    """확정 시 구역 종류·번호·허용시간을 터미널에서 입력받는다."""

    print("\n구역 종류를 선택하세요: " + ", ".join(f"{key}={zone.value}" for key, zone in _TYPE_KEYS.items()))
    key = input("번호: ").strip()
    if key not in _TYPE_KEYS:
        print(f"알 수 없는 선택입니다: {key!r} — 확정을 취소합니다(폴리곤은 유지됩니다).")
        return
    zone_type = _TYPE_KEYS[key]
    default_number = f"{zone_type.value}-{len(annotator.zones) + 1:02d}"
    zone_number = input(f"zone_number [{default_number}]: ").strip() or default_number
    allowed_minutes: float | None = None
    if zone_type in (ZoneType.EV_FAST, ZoneType.EV_SLOW):
        allowed_minutes = float(input("allowed_minutes (분): ").strip())
    try:
        annotator.commit(zone_type=zone_type, zone_number=zone_number, allowed_minutes=allowed_minutes)
    except BaselineError as exc:
        print(f"확정 실패: {exc} — 폴리곤은 유지됩니다.")
        return
    print(f"확정: {zone_number} ({zone_type.value})")


def save(args: argparse.Namespace, annotator: ZoneAnnotator) -> None:
    """페이로드를 쓰고, 쓴 파일을 스스로 다시 읽어 검증한다."""

    payload = annotator.payload()
    args.out.parent.mkdir(parents=True, exist_ok=True)
    args.out.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    registry = ZoneRegistry.from_file(args.out)
    verify_zone_calibration(args)
    print(f"저장 완료: {args.out} (구역 {len(registry.all())}개) — 재파싱과 좌표계 검증을 통과했습니다.")


def main(argv: list[str] | None = None) -> int:
    logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
    args = build_parser().parse_args(argv)
    if args.out.exists():
        answer = input(f"{args.out}가 이미 있습니다. 덮어쓸까요? [y/N]: ").strip().lower()
        if answer != "y":
            print("취소했습니다.")
            return 1
    # verify_zone_calibration이 args.zones_file을 읽으므로 저장 경로를 미리 채워둔다.
    args.zones_file = args.out

    cv2 = _import_cv2()
    frame = grab_reference_frame(args)
    height, width = frame.image.shape[:2]
    annotator = ZoneAnnotator(
        frame_width=width,
        frame_height=height,
        camera_code=args.camera_code,
        calibration=calibration_fingerprint(args.calibration, args.remap_balance),
    )

    def on_mouse(event: int, x: int, y: int, flags: int, param: object) -> None:
        if event == cv2.EVENT_LBUTTONDOWN:
            try:
                annotator.add_point(x, y)
            except BaselineError as exc:
                print(f"클릭 무시: {exc}")
        elif event == cv2.EVENT_RBUTTONDOWN:
            annotator.undo_point()

    window = "annotate zones"
    cv2.namedWindow(window)
    cv2.setMouseCallback(window, on_mouse)
    try:
        while True:
            cv2.imshow(window, draw(frame.image, annotator, cv2))
            key = cv2.waitKey(20) & 0xFF
            if key in (13, 10):          # Enter
                prompt_zone(annotator)
            elif key == ord("u"):
                annotator.undo_zone()
            elif key == 8:               # Backspace
                annotator.undo_point()
            elif key == ord("s"):
                save(args, annotator)
                return 0
            elif key == 27:              # Esc
                print("저장하지 않고 종료합니다.")
                return 1
    finally:
        cv2.destroyAllWindows()


if __name__ == "__main__":
    try:
        sys.exit(main())
    except BaselineError as exc:
        LOGGER.error("%s", exc)
        sys.exit(1)
```

- [ ] **Step 13: 스크립트가 뜨는지 확인 (구문·임포트 점검)**

Run: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/annotate_zones.py --help`
Expected: usage 출력. `ImportError`가 나면 `sys.path` 규약이 깨진 것이므로 리포 루트에서 실행 중인지 확인한다.

- [ ] **Step 14: 실제로 구역을 찍어 `zones_pilot.json` 생성**

Run:
```bash
C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/annotate_zones.py \
  --video docs/video/video1.mp4 \
  --frame-seconds 5 \
  --calibration ai/tracking/camera_calibration.json \
  --remap-balance 0.5 \
  --camera-code PILOT-VIDEO \
  --out ai/tracking/zones_pilot.json
```

찍을 구역 (파일럿 영상 기준): 좌측 주차면 3면(`GENERAL`), 좌측 하단 사선구역(`DISABLED`), 우측 주차면 중 EV 충전 아이콘이 있는 1면(`EV_FAST`, `allowed_minutes=120`), 우측 나머지 2면(`GENERAL`), 가운데 통로(`AISLE`). 총 8개.

Expected: `저장 완료: ai/tracking/zones_pilot.json (구역 8개) — 재파싱과 좌표계 검증을 통과했습니다.`

- [ ] **Step 15: 커밋**

```bash
git add ai/tracking/replay/zone_annotator.py ai/tracking/annotate_zones.py \
        ai/training/tests/test_replay_annotate_zones.py ai/tracking/zones_pilot.json
git commit -m "feat(ai): 대화형 주차구역 폴리곤 등록 도구와 파일럿 zones 정의 추가"
```

---

## Task 3: 리플레이 하네스

**Files:**
- Modify: `ai/tracking/jetson_vehicle_tracking_baseline.py` (`TrackSnapshot` + `ViolationMonitor.track_snapshot`, self-test 3개 추가)
- Create: `ai/tracking/replay/jsonl_publisher.py`, `ai/tracking/replay/overlay.py`, `ai/tracking/replay_pilot_video.py`
- Create: `ai/training/tests/test_replay_publisher.py`, `ai/training/tests/test_replay_overlay.py`, `ai/training/tests/test_replay_determinism.py`
- Modify: `.gitignore`

**Interfaces:**
- Consumes (Task 1, 2): `ViolationEvent(track_id, plate_number, status, zone_id, zone_number, zone_type, overlap_ratio, dwell_seconds, detected_at)`, `to_jsonable(value)`, `ZoneRegistry`, `ParkingZone.zone_number`, `VideoFileFrameSource`, `EndOfVideo`, `EPOCH`
- Produces:
  - `TrackSnapshot(track_id: int, dwell_seconds: float, open_violation: ViolationStatus)`
  - `ViolationMonitor.track_snapshot(now: datetime) -> dict[int, TrackSnapshot]`
  - `JsonlResultPublisher(path: Path)` — context manager, `publish(event)`
  - `OverlayWriter(path: Path, fps: float, frame_size: tuple[int, int], zones: ZoneRegistry)` — `open()` / `write(frame, detections, snapshot, events)` / `close()`

### 커밋 3-A: `track_snapshot()` 접근자

- [ ] **Step 1: 실패하는 self-test 작성**

`ai/tracking/jetson_vehicle_tracking_baseline.py`의 `BaselineLogicTests` 안(예: `test_monitor_attach_plate_updates_track_state` 근처)에 추가:

```python
    def test_track_snapshot_matches_dwell_used_by_update(self) -> None:
        zone = self.make_zone("GEN-01", ZoneType.GENERAL, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)])
        monitor = ViolationMonitor(ZoneRegistry([zone]), min_dwell_seconds=10.0)
        start = datetime(2026, 1, 1, tzinfo=timezone.utc)
        bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
        monitor.update([VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=1, captured_at=start)])
        later = start + timedelta(seconds=4)
        monitor.update([VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=2, captured_at=later)])

        snapshot = monitor.track_snapshot(later)

        self.assertEqual(set(snapshot), {1})
        self.assertAlmostEqual(snapshot[1].dwell_seconds, 4.0)

    def test_track_snapshot_reports_open_violation(self) -> None:
        zone = self.make_zone("DIS-01", ZoneType.DISABLED, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)])
        monitor = ViolationMonitor(ZoneRegistry([zone]), min_dwell_seconds=1.0)
        start = datetime(2026, 1, 1, tzinfo=timezone.utc)
        bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
        monitor.update([VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=1, captured_at=start)])
        later = start + timedelta(seconds=5)
        monitor.update([VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=2, captured_at=later)])

        self.assertEqual(monitor.track_snapshot(later)[1].open_violation, ViolationStatus.RESTRICTED_ZONE)

    def test_track_snapshot_does_not_affect_judgment(self) -> None:
        """오버레이가 판정을 바꾸면 검증 도구가 검증 대상을 오염시킨다."""
        zone = self.make_zone("DIS-01", ZoneType.DISABLED, [(0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4)])
        monitor = ViolationMonitor(ZoneRegistry([zone]), min_dwell_seconds=1.0)
        start = datetime(2026, 1, 1, tzinfo=timezone.utc)
        bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
        monitor.update([VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=1, captured_at=start)])
        later = start + timedelta(seconds=5)

        for _ in range(3):
            monitor.track_snapshot(later)
        events = monitor.update(
            [VehicleBox(track_id=1, bbox=bbox, confidence=0.9, frame_id=2, captured_at=later)]
        )

        self.assertEqual([event.status for event in events], [ViolationStatus.RESTRICTED_ZONE])
```

- [ ] **Step 2: 테스트가 실패함을 확인**

Run: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: FAIL — `AttributeError: 'ViolationMonitor' object has no attribute 'track_snapshot'`

- [ ] **Step 3: `TrackSnapshot` dataclass 추가**

`TrackState` 정의 바로 아래(`ModelInfo` 앞, `:488` 근처)에 추가:

```python
@dataclass(frozen=True)
class TrackSnapshot:
    """오버레이·디버깅용 트랙 상태 스냅샷 (읽기 전용).

    plate_number를 담지 않는다 — 리플레이 검증에는 게이트 OCR 입차 이벤트를
    공급하는 경로가 없어 항상 None이다.
    """

    track_id: int
    dwell_seconds: float
    open_violation: ViolationStatus
```

- [ ] **Step 4: `ViolationMonitor.track_snapshot()` 추가**

`ViolationMonitor.update()` 정의 바로 앞(`:729` 직전)에 추가:

```python
    def track_snapshot(self, now: datetime) -> dict[int, TrackSnapshot]:
        """현재 트랙별 정차 상태를 읽기 전용으로 반환한다. 판정에 영향을 주지 않는다.

        update()는 중복 억제 때문에 "새로 발생한" 이벤트만 반환하므로, 매 프레임
        "이 차가 몇 초 정차했고 지금 어떤 상태인가"를 그리려면 누적 상태가 필요하다.
        오버레이가 이를 재계산하면 화면에 보이는 값과 실제 판정이 갈라질 수 있어,
        검증 도구가 검증 대상과 다른 답을 내게 된다.

        dwell 계산식은 update()가 dwell_by_track을 채울 때 쓰는 것과 같아야 한다.
        """

        return {
            track_id: TrackSnapshot(
                track_id=track_id,
                dwell_seconds=(now - state.stationary_since).total_seconds(),
                open_violation=state.open_violation,
            )
            for track_id, state in self._tracks.items()
        }
```

- [ ] **Step 5: self-test가 전부 통과함을 확인**

Run: `C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/jetson_vehicle_tracking_baseline.py --self-test`
Expected: `"tests_run": 57, "status": "SUCCESS"` (Task 1 후 54개 + 신규 3개)

- [ ] **Step 6: 커밋**

```bash
git add ai/tracking/jetson_vehicle_tracking_baseline.py
git commit -m "feat(ai): 오버레이용 읽기 전용 트랙 상태 접근자 track_snapshot 추가"
```

### 커밋 3-B: `JsonlResultPublisher`

- [ ] **Step 7: 실패하는 테스트 작성**

Create `ai/training/tests/test_replay_publisher.py`:

```python
"""JsonlResultPublisher 계약 테스트.

바이트 단위 결정론이 핵심이다. 같은 영상·같은 설정을 다시 돌렸을 때 출력이
바이트로 같아야 파라미터 변경의 영향을 diff로 회귀 검사할 수 있다.
"""

import json
from datetime import datetime, timezone

from jetson_vehicle_tracking_baseline import ViolationEvent, ViolationStatus, ZoneType
from replay.jsonl_publisher import JsonlResultPublisher


def make_event(track_id=1):
    return ViolationEvent(
        track_id=track_id,
        plate_number=None,
        status=ViolationStatus.RESTRICTED_ZONE,
        zone_id=3,
        zone_number="DIS-01",
        zone_type=ZoneType.DISABLED,
        overlap_ratio=0.5123456789,
        dwell_seconds=42.5,
        detected_at=datetime(2026, 1, 1, tzinfo=timezone.utc),
    )


def test_writes_one_json_object_per_line(tmp_path):
    path = tmp_path / "events.jsonl"
    with JsonlResultPublisher(path=path) as publisher:
        publisher.publish(make_event(1))
        publisher.publish(make_event(2))

    lines = path.read_text(encoding="utf-8").splitlines()
    assert [json.loads(line)["track_id"] for line in lines] == [1, 2]


def test_event_fields_round_trip(tmp_path):
    path = tmp_path / "events.jsonl"
    with JsonlResultPublisher(path=path) as publisher:
        publisher.publish(make_event())

    record = json.loads(path.read_text(encoding="utf-8").splitlines()[0])
    assert record["status"] == "RESTRICTED_ZONE"
    assert record["zone_id"] == 3
    assert record["zone_number"] == "DIS-01"
    assert record["zone_type"] == "DISABLED"
    assert record["detected_at"] == "2026-01-01T00:00:00+00:00"


def test_same_event_serializes_byte_identically(tmp_path):
    first, second = tmp_path / "a.jsonl", tmp_path / "b.jsonl"
    for path in (first, second):
        with JsonlResultPublisher(path=path) as publisher:
            publisher.publish(make_event())

    assert first.read_bytes() == second.read_bytes()


def test_creates_parent_directory(tmp_path):
    path = tmp_path / "nested" / "events.jsonl"
    with JsonlResultPublisher(path=path) as publisher:
        publisher.publish(make_event())

    assert path.exists()
```

- [ ] **Step 8: 테스트가 실패함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_publisher.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'replay.jsonl_publisher'`

- [ ] **Step 9: 구현**

Create `ai/tracking/replay/jsonl_publisher.py`:

```python
"""위반 이벤트를 JSONL 파일로 발행한다."""

from __future__ import annotations

import json
from pathlib import Path
from typing import Any, TextIO

from jetson_vehicle_tracking_baseline import BaselineError, ViolationEvent, to_jsonable


class JsonlResultPublisher:
    """ViolationEvent를 한 줄에 하나씩 JSONL로 쓴다.

    직렬화는 baseline의 to_jsonable을 재사용한다 — StdoutResultPublisher와 규칙이
    갈라지면 검증 결과를 실제 발행 형식과 비교할 수 없게 된다.

    sort_keys로 키 순서를 고정하는 이유는 결정론이다. 같은 입력에 바이트로 같은
    출력이 나와야 파라미터를 바꿔가며 diff로 회귀 검사를 할 수 있다.
    """

    def __init__(self, *, path: Path) -> None:
        self._path = path
        self._handle: TextIO | None = None

    def __enter__(self) -> "JsonlResultPublisher":
        self.open()
        return self

    def __exit__(self, *exc_info: Any) -> None:
        self.close()

    def open(self) -> None:
        """출력 파일을 새로 만든다. 상위 디렉터리가 없으면 만든다."""

        if self._handle is not None:
            return
        self._path.parent.mkdir(parents=True, exist_ok=True)
        self._handle = self._path.open("w", encoding="utf-8", newline="\n")

    def publish(self, event: ViolationEvent) -> None:
        """이벤트 한 건을 JSON 한 줄로 쓴다."""

        if self._handle is None:
            raise BaselineError("JSONL 파일이 열려 있지 않습니다. open()을 먼저 호출하세요.")
        self._handle.write(
            json.dumps(to_jsonable(event), ensure_ascii=False, sort_keys=True) + "\n"
        )

    def close(self) -> None:
        """파일 핸들을 닫는다."""

        handle, self._handle = self._handle, None
        if handle is not None:
            handle.close()
```

- [ ] **Step 10: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_publisher.py -v`
Expected: 4 passed

- [ ] **Step 11: 커밋**

```bash
git add ai/tracking/replay/jsonl_publisher.py ai/training/tests/test_replay_publisher.py
git commit -m "feat(ai): 위반 이벤트 JSONL 발행기 추가"
```

### 커밋 3-C: `OverlayWriter`

- [ ] **Step 12: 실패하는 테스트 작성**

Create `ai/training/tests/test_replay_overlay.py`:

```python
"""OverlayWriter 계약 테스트.

픽셀 내용은 검증하지 않는다 — 그림이 맞는지는 사람이 보는 것이 이 도구의 목적이다.
대신 프레임 유실, 입력 배열 오염, 뒤늦은 인코더 실패를 막는다.
"""

from datetime import datetime, timezone

import cv2
import numpy as np
import pytest
from jetson_vehicle_tracking_baseline import (
    BaselineError,
    BoundingBox,
    CapturedFrame,
    ParkingZone,
    NormalizedPolygon,
    TrackSnapshot,
    VehicleBox,
    ViolationStatus,
    ZoneRegistry,
    ZoneType,
)
from replay.overlay import OverlayWriter

WIDTH, HEIGHT = 64, 48


def make_registry():
    return ZoneRegistry(
        [
            ParkingZone(
                zone_id=1,
                zone_number="GEN-01",
                zone_type=ZoneType.GENERAL,
                polygon=NormalizedPolygon(((0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4))),
            ),
            ParkingZone(
                zone_id=2,
                zone_number="AISLE-01",
                zone_type=ZoneType.AISLE,
                polygon=NormalizedPolygon(((0.5, 0.0), (0.9, 0.0), (0.9, 0.9), (0.5, 0.9))),
            ),
        ]
    )


def make_frame(frame_id=1):
    return CapturedFrame(
        frame_id=frame_id,
        captured_at=datetime(1970, 1, 1, tzinfo=timezone.utc),
        image=np.full((HEIGHT, WIDTH, 3), 100, dtype=np.uint8),
    )


def make_detection(track_id=1):
    return VehicleBox(
        track_id=track_id,
        bbox=BoundingBox(0.1, 0.1, 0.3, 0.3),
        confidence=0.9,
        frame_id=1,
        captured_at=datetime(1970, 1, 1, tzinfo=timezone.utc),
    )


def make_snapshot(track_id=1, status=ViolationStatus.OBSERVING):
    return {track_id: TrackSnapshot(track_id=track_id, dwell_seconds=3.5, open_violation=status)}


def test_writes_one_output_frame_per_input_frame(tmp_path):
    path = tmp_path / "overlay.mp4"
    writer = OverlayWriter(path=path, fps=30.0, frame_size=(WIDTH, HEIGHT), zones=make_registry())
    writer.open()
    try:
        for frame_id in range(1, 6):
            writer.write(make_frame(frame_id), [make_detection()], make_snapshot(), [])
    finally:
        writer.close()

    capture = cv2.VideoCapture(str(path))
    try:
        written = int(capture.get(cv2.CAP_PROP_FRAME_COUNT))
    finally:
        capture.release()
    assert written == 5


def test_does_not_mutate_input_image(tmp_path):
    """RemapFrameSource는 dst 버퍼를 재사용하므로 원본을 그리면 다음 프레임이 오염된다."""
    writer = OverlayWriter(
        path=tmp_path / "overlay.mp4", fps=30.0, frame_size=(WIDTH, HEIGHT), zones=make_registry()
    )
    frame = make_frame()
    before = frame.image.copy()
    writer.open()
    try:
        writer.write(frame, [make_detection()], make_snapshot(), [])
    finally:
        writer.close()

    assert np.array_equal(frame.image, before)


def test_write_before_open_raises(tmp_path):
    writer = OverlayWriter(
        path=tmp_path / "overlay.mp4", fps=30.0, frame_size=(WIDTH, HEIGHT), zones=make_registry()
    )

    with pytest.raises(BaselineError):
        writer.write(make_frame(), [], {}, [])


def test_open_fails_fast_on_invalid_frame_size(tmp_path):
    """14,712프레임을 다 돌린 뒤 저장에 실패하면 낭비다.

    frame_size=(0,0)을 쓰는 이유는 실측이다 — 이 환경의 cv2는 fps=0을 조용히
    받아들여(isOpened()==True) 인코더 거부 테스트로 쓸 수 없다.
    """
    writer = OverlayWriter(
        path=tmp_path / "x.mp4",
        fps=30.0,
        frame_size=(0, 0),
        zones=make_registry(),
    )

    with pytest.raises(BaselineError):
        writer.open()


def test_handles_frame_with_no_detections(tmp_path):
    path = tmp_path / "overlay.mp4"
    writer = OverlayWriter(path=path, fps=30.0, frame_size=(WIDTH, HEIGHT), zones=make_registry())
    writer.open()
    try:
        writer.write(make_frame(), [], {}, [])
    finally:
        writer.close()

    assert path.exists()
```

- [ ] **Step 13: 테스트가 실패함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_overlay.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'replay.overlay'`

- [ ] **Step 14: 구현**

Create `ai/tracking/replay/overlay.py`:

```python
"""판정 결과를 프레임 위에 그려 mp4로 인코딩한다."""

from __future__ import annotations

from pathlib import Path
from typing import Any, Mapping, Sequence

from jetson_vehicle_tracking_baseline import (
    BaselineError,
    CapturedFrame,
    TrackSnapshot,
    VehicleBox,
    ViolationEvent,
    ViolationStatus,
    ZoneRegistry,
    ZoneType,
    _import_cv2,
)

# 구역 종류별 색 (BGR).
_ZONE_COLORS: dict[ZoneType, tuple[int, int, int]] = {
    ZoneType.GENERAL: (0, 200, 0),
    ZoneType.DISABLED: (0, 128, 255),
    ZoneType.EV_FAST: (255, 128, 0),
    ZoneType.EV_SLOW: (255, 200, 0),
    ZoneType.AISLE: (128, 128, 128),
    ZoneType.ENTRY_EXIT: (200, 0, 200),
}
# 전용구역은 굵게, 통로·입출차 참조 도형은 얇게 그려 한눈에 구분되게 한다.
_THICK_ZONE_TYPES = frozenset({ZoneType.DISABLED, ZoneType.EV_FAST, ZoneType.EV_SLOW})
# 판정 상태별 bbox 색 (BGR). 미등록 상태(향후 추가되는 위반)는 빨강으로 떨어진다.
_STATUS_COLORS: dict[ViolationStatus, tuple[int, int, int]] = {
    ViolationStatus.NONE: (160, 160, 160),
    ViolationStatus.OBSERVING: (0, 220, 220),
}
_VIOLATION_COLOR = (0, 0, 255)


class OverlayWriter:
    """구역·bbox·정차시간·판정상태를 그린 프레임을 mp4로 쓴다."""

    def __init__(
        self, *, path: Path, fps: float, frame_size: tuple[int, int], zones: ZoneRegistry
    ) -> None:
        self._path = path
        self._fps = fps
        self._frame_size = frame_size
        self._zones = zones
        self._writer: Any | None = None
        self._event_count = 0

    def open(self) -> None:
        """인코더를 연다. 여기서 실패해야 프레임을 다 돌린 뒤 낭비하지 않는다."""

        if self._writer is not None:
            return
        cv2 = _import_cv2()
        self._path.parent.mkdir(parents=True, exist_ok=True)
        writer = cv2.VideoWriter(
            str(self._path), cv2.VideoWriter_fourcc(*"mp4v"), self._fps, self._frame_size
        )
        if not writer.isOpened():
            writer.release()
            raise BaselineError(
                f"오버레이 mp4 인코더를 열 수 없습니다: {self._path} "
                f"(fps={self._fps}, size={self._frame_size})"
            )
        self._writer = writer

    def write(
        self,
        frame: CapturedFrame,
        detections: Sequence[VehicleBox],
        snapshot: Mapping[int, TrackSnapshot],
        events: Sequence[ViolationEvent],
    ) -> None:
        """한 프레임을 그려서 쓴다."""

        if self._writer is None:
            raise BaselineError("오버레이가 초기화되지 않았습니다. open()을 먼저 호출하세요.")
        cv2 = _import_cv2()
        self._event_count += len(events)
        # 원본을 그리면 안 된다 — RemapFrameSource가 dst 버퍼를 재사용하므로
        # 다음 프레임에 이번 낙서가 남는다.
        canvas = cv2.cvtColor(frame.image, cv2.COLOR_RGB2BGR).copy()
        self._draw_zones(canvas, cv2)
        self._draw_tracks(canvas, detections, snapshot, cv2)
        self._draw_header(canvas, frame, events, cv2)
        self._writer.write(canvas)

    def _draw_zones(self, canvas: Any, cv2: Any) -> None:
        import numpy as np

        height, width = canvas.shape[:2]
        for zone in self._zones.all():
            color = _ZONE_COLORS.get(zone.zone_type, (255, 255, 255))
            thickness = 3 if zone.zone_type in _THICK_ZONE_TYPES else 1
            points = np.array(
                [[int(x * width), int(y * height)] for x, y in zone.polygon.points], dtype=np.int32
            )
            cv2.polylines(canvas, [points], isClosed=True, color=color, thickness=thickness)
            cv2.putText(
                canvas, zone.zone_number, tuple(points[0]),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 1,
            )

    def _draw_tracks(
        self,
        canvas: Any,
        detections: Sequence[VehicleBox],
        snapshot: Mapping[int, TrackSnapshot],
        cv2: Any,
    ) -> None:
        height, width = canvas.shape[:2]
        for detection in detections:
            state = snapshot.get(detection.track_id)
            status = state.open_violation if state else ViolationStatus.NONE
            dwell = state.dwell_seconds if state else 0.0
            color = _STATUS_COLORS.get(status, _VIOLATION_COLOR)
            x1 = int(detection.bbox.x1 * width)
            y1 = int(detection.bbox.y1 * height)
            x2 = int(detection.bbox.x2 * width)
            y2 = int(detection.bbox.y2 * height)
            cv2.rectangle(canvas, (x1, y1), (x2, y2), color, 2)
            cv2.putText(
                canvas,
                f"#{detection.track_id} {dwell:.0f}s {status.value}",
                (x1, max(12, y1 - 6)),
                cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 1,
            )

    def _draw_header(
        self, canvas: Any, frame: CapturedFrame, events: Sequence[ViolationEvent], cv2: Any
    ) -> None:
        cv2.putText(
            canvas,
            f"frame={frame.frame_id} t={frame.captured_at.isoformat()} events={self._event_count}",
            (10, 20), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (255, 255, 255), 1,
        )
        for index, event in enumerate(events):
            # 스크럽으로 위반 발생 순간을 찾을 수 있게 그 프레임에만 배너를 남긴다.
            cv2.putText(
                canvas,
                f"NEW {event.status.value} #{event.track_id} zone={event.zone_number or '-'}",
                (10, 44 + index * 22), cv2.FONT_HERSHEY_SIMPLEX, 0.6, _VIOLATION_COLOR, 2,
            )

    def close(self) -> None:
        """인코더를 닫는다."""

        writer, self._writer = self._writer, None
        if writer is not None:
            writer.release()
```

- [ ] **Step 15: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_overlay.py -v`
Expected: 5 passed

- [ ] **Step 16: 커밋**

```bash
git add ai/tracking/replay/overlay.py ai/training/tests/test_replay_overlay.py
git commit -m "feat(ai): 판정 결과 오버레이 mp4 렌더러 추가"
```

### 커밋 3-D: 리플레이 진입 스크립트 + 결정론 테스트

- [ ] **Step 17: 진입 스크립트 작성**

Create `ai/tracking/replay_pilot_video.py`:

```python
#!/usr/bin/env python3
"""녹화된 파일럿 영상을 판정 파이프라인에 흘려넣어 오버레이 영상과 이벤트 로그를 만든다.

판정 로직은 건드리지 않는다. 프레임 공급과 결과 발행만 교체해서, 실제 런타임과
같은 ViolationMonitor가 같은 파라미터로 내리는 판정을 관찰한다.

리포 루트에서 실행한다:
    python ai/tracking/replay_pilot_video.py --video docs/video/video1.mp4 \
        --zones-file ai/tracking/zones_pilot.json \
        --calibration ai/tracking/camera_calibration.json \
        --model-path ai/training/runs/.../weights/best.pt \
        --min-dwell-seconds 20 \
        --out-video out/video1_overlay.mp4 --out-events out/video1_events.jsonl
"""

from __future__ import annotations

import argparse
import logging
from pathlib import Path
import sys

from jetson_vehicle_tracking_baseline import (
    BaselineError,
    RemapFrameSource,
    UltralyticsVehicleTracker,
    ViolationMonitor,
    ZoneRegistry,
    build_parser as build_baseline_parser,
    verify_zone_calibration,
)
from replay.jsonl_publisher import JsonlResultPublisher
from replay.overlay import OverlayWriter
from replay.video_source import EPOCH, EndOfVideo, VideoFileFrameSource

LOGGER = logging.getLogger("replay_pilot_video")

# 판정 파라미터의 기본값은 baseline이 단일 출처다. 여기서 따로 정의하면 두 값이
# 갈라져 검증 결과가 실제 런타임 동작과 달라진다.
_INHERITED_DEFAULTS = (
    "model_path",
    "tracker_config",
    "confidence",
    "min_overlap_ratio",
    "spot_intrusion_ratio",
    "min_dwell_seconds",
    "movement_epsilon",
    "track_grace_seconds",
    "entry_match_window_seconds",
    "entry_zone_min_overlap_ratio",
    "remap_balance",
)


def build_parser() -> argparse.ArgumentParser:
    baseline_defaults = build_baseline_parser().parse_args(["--self-test"])
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--video", type=Path, required=True)
    parser.add_argument("--zones-file", type=Path, required=True)
    parser.add_argument("--calibration", type=Path, default=None)
    parser.add_argument("--out-video", type=Path, required=True)
    parser.add_argument("--out-events", type=Path, required=True)
    parser.add_argument("--start-seconds", type=float, default=0.0)
    parser.add_argument("--end-seconds", type=float, default=None)
    parser.add_argument(
        "--log-level", choices=("DEBUG", "INFO", "WARNING", "ERROR"), default="INFO"
    )
    for name in _INHERITED_DEFAULTS:
        parser.add_argument(f"--{name.replace('_', '-')}", default=getattr(baseline_defaults, name))
    return parser


def coerce_numeric_args(args: argparse.Namespace) -> None:
    """baseline에서 상속한 기본값은 이미 올바른 타입이지만, CLI로 준 값은 문자열이다."""

    for name in _INHERITED_DEFAULTS:
        if name in ("model_path", "tracker_config"):
            continue
        setattr(args, name, float(getattr(args, name)))


def warn_if_dwell_exceeds_video(min_dwell_seconds: float, video_seconds: float) -> None:
    """이 설정으로 위반이 발생할 수 없으면 알린다.

    min_dwell_seconds 기본값은 600초(10분)인데 파일럿 영상은 최장 490초다.
    침묵하면 "위반 0건"을 정상 동작으로 오독한다.
    """

    if min_dwell_seconds >= video_seconds:
        LOGGER.warning(
            "min_dwell_seconds(%.1fs)가 영상 길이(%.1fs) 이상입니다 — 이 설정으로는 위반이 "
            "발생할 수 없습니다. 검증에는 20~30초를 권합니다.",
            min_dwell_seconds,
            video_seconds,
        )


def run(args: argparse.Namespace) -> int:
    """영상 → 트래커 → 판정 → 오버레이·JSONL 루프를 끝까지 돌린다."""

    zones = ZoneRegistry.from_file(args.zones_file)
    verify_zone_calibration(args)

    inner = VideoFileFrameSource(
        path=args.video, t0=EPOCH, start_seconds=args.start_seconds, end_seconds=args.end_seconds
    )
    inner.open()
    fps, frame_size = inner.fps, inner.frame_size
    effective_seconds = args.end_seconds if args.end_seconds is not None else inner.duration_seconds
    warn_if_dwell_exceeds_video(args.min_dwell_seconds, effective_seconds - args.start_seconds)

    source = (
        RemapFrameSource(
            inner=inner, calibration_path=str(args.calibration), balance=args.remap_balance
        )
        if args.calibration is not None
        else inner
    )
    tracker = UltralyticsVehicleTracker(
        model_path=args.model_path, tracker_config=args.tracker_config, confidence=args.confidence
    )
    monitor = ViolationMonitor(
        zones,
        min_overlap_ratio=args.min_overlap_ratio,
        min_dwell_seconds=args.min_dwell_seconds,
        movement_epsilon=args.movement_epsilon,
        track_grace_seconds=args.track_grace_seconds,
        spot_intrusion_ratio=args.spot_intrusion_ratio,
        entry_match_window_seconds=args.entry_match_window_seconds,
        entry_zone_min_overlap_ratio=args.entry_zone_min_overlap_ratio,
    )
    overlay = OverlayWriter(path=args.out_video, fps=fps, frame_size=frame_size, zones=zones)
    events_out = JsonlResultPublisher(path=args.out_events)

    total_events = 0
    frames = 0
    # RemapFrameSource.open()은 inner.open()을 다시 부르지만 두 번째는 무시된다.
    source.open()
    overlay.open()
    events_out.open()
    try:
        tracker.open()
        try:
            while True:
                try:
                    frame = source.capture()
                except EndOfVideo:
                    break
                detections = tracker.track(frame)
                new_events = monitor.update(detections)
                snapshot = monitor.track_snapshot(frame.captured_at)
                for event in new_events:
                    events_out.publish(event)
                total_events += len(new_events)
                overlay.write(frame, detections, snapshot, new_events)
                frames += 1
                if frames % 300 == 0:
                    LOGGER.info("%d 프레임 처리, 이벤트 %d건", frames, total_events)
        finally:
            tracker.close()
    finally:
        # 중단해도 여기까지 쓴 프레임은 볼 수 있어야 한다.
        events_out.close()
        overlay.close()
        source.close()

    LOGGER.info(
        "완료: %d 프레임, 이벤트 %d건 → %s / %s", frames, total_events, args.out_video, args.out_events
    )
    if total_events == 0:
        LOGGER.warning(
            "위반 이벤트가 0건입니다. min_dwell_seconds(%.1fs), min_overlap_ratio(%.2f), "
            "zones 폴리곤이 영상과 맞는지 오버레이를 확인하세요.",
            args.min_dwell_seconds,
            args.min_overlap_ratio,
        )
    return 0


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    logging.basicConfig(level=getattr(logging, args.log_level), format="%(levelname)s %(message)s")
    coerce_numeric_args(args)
    return run(args)


if __name__ == "__main__":
    try:
        sys.exit(main())
    except BaselineError as exc:
        LOGGER.error("%s", exc)
        sys.exit(1)
```

- [ ] **Step 18: 결정론 테스트 작성**

Create `ai/training/tests/test_replay_determinism.py`:

```python
"""리플레이 결정론 테스트 — 이 검증 하네스의 토대.

같은 영상·같은 설정이면 이벤트 JSONL이 바이트로 같아야, 파라미터를 바꿔가며
diff로 회귀 검사를 할 수 있다. 판정이 벽시계를 쓰지 않는다는 성질에 의존한다.
"""

from datetime import datetime, timedelta, timezone

import pytest
from jetson_vehicle_tracking_baseline import (
    BoundingBox,
    NormalizedPolygon,
    ParkingZone,
    VehicleBox,
    ViolationMonitor,
    ZoneRegistry,
    ZoneType,
)
from replay.jsonl_publisher import JsonlResultPublisher
from replay.video_source import EPOCH


def make_monitor():
    zone = ParkingZone(
        zone_id=1,
        zone_number="DIS-01",
        zone_type=ZoneType.DISABLED,
        polygon=NormalizedPolygon(((0.0, 0.0), (0.4, 0.0), (0.4, 0.4), (0.0, 0.4))),
    )
    return ViolationMonitor(ZoneRegistry([zone]), min_dwell_seconds=1.0)


def replay(path, t0, fps=30.0, frames=90):
    """트래커를 스텁으로 대체하고 판정 → JSONL 경로만 결정론적으로 돌린다."""
    monitor = make_monitor()
    bbox = BoundingBox(0.1, 0.1, 0.3, 0.3)
    with JsonlResultPublisher(path=path) as publisher:
        for index in range(frames):
            captured_at = t0 + timedelta(seconds=index / fps)
            detections = [
                VehicleBox(
                    track_id=1, bbox=bbox, confidence=0.9, frame_id=index + 1, captured_at=captured_at
                )
            ]
            for event in monitor.update(detections):
                publisher.publish(event)
    return path.read_bytes()


def test_two_runs_produce_byte_identical_events(tmp_path):
    first = replay(tmp_path / "a.jsonl", EPOCH)
    second = replay(tmp_path / "b.jsonl", EPOCH)

    assert first == second
    assert first, "이벤트가 하나도 없으면 결정론을 확인한 것이 아니다"


def test_shifting_t0_shifts_event_timestamps_only(tmp_path):
    import json

    base = tmp_path / "base.jsonl"
    shifted = tmp_path / "shifted.jsonl"
    offset = timedelta(hours=3)
    replay(base, EPOCH)
    replay(shifted, EPOCH + offset)

    base_records = [json.loads(line) for line in base.read_text(encoding="utf-8").splitlines()]
    shifted_records = [json.loads(line) for line in shifted.read_text(encoding="utf-8").splitlines()]

    assert len(base_records) == len(shifted_records)
    for before, after in zip(base_records, shifted_records):
        assert datetime.fromisoformat(after["detected_at"]) - datetime.fromisoformat(
            before["detected_at"]
        ) == offset
        assert before["status"] == after["status"]
        assert before["dwell_seconds"] == after["dwell_seconds"]
```

- [ ] **Step 19: 테스트가 통과함을 확인**

Run: `cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests/test_replay_determinism.py -v`
Expected: 2 passed

- [ ] **Step 20: `.gitignore`에 `out/` 추가**

`.gitignore`에 다음 두 줄을 추가한다 (이미 있으면 건너뛴다):

```
# 리플레이 검증 산출물 (오버레이 mp4 / 이벤트 JSONL)
out/
```

- [ ] **Step 21: 실제 영상으로 짧게 돌려 배선 확인**

먼저 30초만 잘라 빠르게 확인한다.

```bash
C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/replay_pilot_video.py \
  --video docs/video/video1.mp4 \
  --zones-file ai/tracking/zones_pilot.json \
  --calibration ai/tracking/camera_calibration.json \
  --remap-balance 0.5 \
  --model-path ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt \
  --min-dwell-seconds 20 \
  --end-seconds 30 \
  --out-video out/video1_smoke_overlay.mp4 \
  --out-events out/video1_smoke_events.jsonl
```

Expected: `완료: 900 프레임, 이벤트 N건 → ...`. 좌표계 불일치 에러가 나면 `zones_pilot.json`을 `--remap-balance 0.5`로 다시 찍는다.

- [ ] **Step 22: 전체 테스트 확인**

Run:
```bash
C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/jetson_vehicle_tracking_baseline.py --self-test
cd ai/training && C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe -m pytest tests -v
```
Expected: self-test 57개 SUCCESS, pytest 전부 통과

- [ ] **Step 23: 커밋**

```bash
git add ai/tracking/replay_pilot_video.py ai/training/tests/test_replay_determinism.py .gitignore
git commit -m "feat(ai): 파일럿 영상 리플레이 검증 하네스 추가"
```

- [ ] **Step 24: 영상 3개 전체 실행 (산출물 생성)**

```bash
for name in video1 video2 video3; do
  C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/replay_pilot_video.py \
    --video docs/video/$name.mp4 \
    --zones-file ai/tracking/zones_pilot.json \
    --calibration ai/tracking/camera_calibration.json \
    --remap-balance 0.5 \
    --model-path ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt \
    --min-dwell-seconds 20 \
    --out-video out/${name}_overlay.mp4 \
    --out-events out/${name}_events.jsonl
done
```

Expected: 3개 오버레이 mp4와 3개 JSONL 생성. 산출물은 커밋하지 않는다.

- [ ] **Step 25: 결정론 실측 확인**

```bash
C:/kiddo/ssafy/pjt1/ai/training/.venv/Scripts/python.exe ai/tracking/replay_pilot_video.py \
  --video docs/video/video1.mp4 --zones-file ai/tracking/zones_pilot.json \
  --calibration ai/tracking/camera_calibration.json --remap-balance 0.5 \
  --model-path ai/training/runs/detect/runs/train/vehicle_detector-yolov8s-20260729-153946/weights/best.pt \
  --min-dwell-seconds 20 \
  --out-video out/video1_overlay_2.mp4 --out-events out/video1_events_2.jsonl
diff out/video1_events.jsonl out/video1_events_2.jsonl && echo "결정론 확인"
```

Expected: 차이 없음. 차이가 있으면 GPU 비결정성이 판정까지 번진 것이므로 원인을 기록한다 — 회귀 검사에 diff를 쓸 수 없다는 뜻이라 중요한 발견이다.

---

## 후속 작업 (별도 Task, 이 계획의 범위 밖)

오버레이 영상 3개를 사람이 보고 아래를 `docs/superpowers/reviews/`에 기록한다. **이것이 이 작업 전체의 목적이다.**

1. **True positive** — 실제 위반 상황에서 이벤트가 뜨는가
2. **False positive** — 통로 통과 중 `AISLE_BLOCK`, 정착 전 `LINE_CROSS` → `DOUBLE_PARK` 플래핑
3. **`track_id` 연속성** — 끊기면 `ViolationMonitor.update`가 `state.stationary_since`를 리셋해 위반이 영구히 발생하지 않는다. baseline 모듈 docstring의 "아직 다루지 않은 부분"이 이미 우려로 적어둔 항목이며 이 검증의 최대 수확이 될 부분
4. **임계값 적정성** — `min_overlap_ratio` 0.40, `spot_intrusion_ratio` 0.15, `movement_epsilon` 0.01이 모형 스케일에서 타당한가

판정 규칙 조정은 그 결과에 따라 또 별도 Task로 분리한다 — 검증 도구와 검증 대상을 같은 MR에서 바꾸면 무엇이 개선인지 알 수 없다.

또한 설계 문서 §11에 적힌 대로 [구역 계약 스펙](../specs/2026-07-30-parking-zone-contract-design.md)의 §2 제외 항목, §12 한계 3, §9 `zoneId` 출처, §13 구현 순서를 갱신한다.
