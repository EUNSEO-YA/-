# 주차구역 폴리곤 등록·동기화 계약 설계

- 작성일: 2026-07-30
- 범위: AI(Jetson) ↔ 백엔드 인터페이스 계약 + `parking_zones` 스키마 변경
- 관련 문서: [AI 파트 설계 §5.0](./2026-07-22-smart-parking-ai-design.md), [백엔드 설계 §4.2](./2026-07-22-smart-parking-backend-design.md), `docs/API 명세서.md`

## 1. 배경

천장 카메라 기반 위반 판정은 주차면·통행로 경계를 **매 프레임 탐지하지 않는다**. 카메라가 고정되어 시야가 바뀌지 않으므로, 설치 시 관리자가 영상 좌표계에 폴리곤을 1회 등록하고 이후에는 "폴리곤 vs 차량 bbox 겹침 계산"만 수행한다(AI 설계 §117).

현재 상태:

- **판정 로직과 스키마는 완성** — `NormalizedPolygon`(`ai/tracking/jetson_vehicle_tracking_baseline.py:100`), `ParkingZone`(:230), `ZoneRegistry`(:239), `overlap_ratio`(:206), `zone_coverage_ratio`(:216)
- **실제 좌표값을 담은 파일은 없음** — 레포·워킹트리 어디에도 zones.json이 존재하지 않는다
- **전달 경로가 없음** — `GET /api/hw/parking-zones`(API 명세서 20행), `POST /internal/zones`(백엔드 설계 148행) 둘 다 `Not started`이고 요청·응답 바디가 정의된 곳이 없다. 백엔드에 `hw` 패키지나 zone DTO/컨트롤러도 없다

이 문서는 그 계약을 확정한다.

## 2. 범위

**포함**

1. `cameras` 테이블 신설, `parking_zones` 스키마 변경 (`V2__zone_geometry.sql`)
2. `POST /internal/zones` — 등록/시드
3. `GET /api/hw/parking-zones` — Jetson 동기화
4. 좌표계 지문 검증 규칙
5. Jetson 기동·동기화 생명주기
6. 위 변경에 따른 AI 쪽 코드 수정

**제외**

- 관리자 웹 폴리곤 에디터 — `frontend/`에 관리자 앱이 아예 없다(입주민용 `baro-app` 하나뿐). 별도 서브프로젝트
- 카메라 물리 이동 감지 — §12 후속 과제

**갱신(2026-07-30)**: "폴리곤 좌표를 찍는 GUI/CLI 도구"를 제외 항목에서 해제했다. 제외 근거는 "관리자 웹이 없어 UI를 넣으면 범위가 서브프로젝트급으로 커진다"였는데, [파일럿 영상 리플레이 검증 설계](./2026-07-30-pilot-video-replay-validation-design.md)가 만드는 `ai/tracking/annotate_zones.py`는 관리자 웹이 아니라 **개발자용 로컬 CLI**라 그 근거에 해당하지 않는다. 산출물이 §6.1 POST 바디로 바로 파생되어 §7.1의 "provenance 붙여넣기" 절차를 자동화한다. 이에 따라 §12 한계 3도 갱신했다.

## 3. 결정 요약

| # | 결정 | 근거 |
|---|---|---|
| 1 | 폴리곤은 수동 작성 후 `POST /internal/zones`로 시드 | 관리자 웹이 없어 UI를 넣으면 범위가 서브프로젝트급으로 커진다 |
| 2 | `zone_type` 6종을 `parking_zones` 한 테이블에 유지 | AI 코드 변경 0, 테이블 1개, 엔드포인트 1개. 대가는 §11 한계 2 |
| 3 | `cameras` 테이블 신설, 지문은 여기 보관 | 지문은 카메라 속성이다. 구역 행마다 복사하면 구역 하나만 재등록해도 같은 카메라 행들의 지문이 갈라지고, 그 부조화를 DB가 막지 못한다 |
| 4 | `zoneId`(Long) = 기계 식별, `zoneNumber`(String) = 사람용. 둘 다 응답에 포함 | `POST /api/hw/parking/parked`가 이미 `zoneId`로 명세됨(API 명세서 23행) |
| 5 | 동기화는 부팅 시 1회 GET + 캐시 폴백 | 폴리곤은 "설치 시 1회 등록"이라 런타임 교체는 진행 중 트랙 상태(dwell 타이머·홈 구역)를 무효화하는 복잡도를 부른다 |
| 6 | 지문 불일치 시 기동 거부 | `verify_zone_calibration`(:1261)의 기존 관례. 조용히 어긋난 채 도는 것보다 안 켜지는 게 낫다 |
| 7 | `cameraCode`를 API가 들고 다닌다 | 지금 비용은 양쪽 1줄, 나중에 추가하면 팀 간 계약 변경이 된다 |

## 4. 좌표계 계약

모든 폴리곤 좌표는 아래 기준을 따른다. 이 기준이 어긋나면 에러 없이 판정만 틀어지므로 §7에서 기계적으로 검증한다.

| 항목 | 규정 |
|---|---|
| 원점·축 | 프레임 좌상단 (0,0), x 오른쪽 증가, y **아래쪽** 증가 (OpenCV/YOLO 관례) |
| 단위 | 픽셀이 아닌 정규화 값. `x = pixel_x / frame_width`, `y = pixel_y / frame_height` |
| 범위 | `0.0 <= x <= 1.0`, `0.0 <= y <= 1.0`, 유한값만 |
| 기준 프레임 | **fisheye remap 보정을 통과한 뒤의 프레임** (원본 카메라 프레임 아님) |
| 정점 | 3개 이상, 단순 다각형(자기교차 없음) 가정 |
| 정점 순서 | CW/CCW 무관 — 면적 계산이 shoelace + `abs()`(:203) |

정규화를 쓰는 이유는 차량 bbox도 동일 방식으로 정규화되기 때문이다(:1058-1061):

```python
nx1 = max(0.0, min(1.0, x1 / image_width))
```

덕분에 `--width/--height`를 1280×720에서 1920×1080으로 바꿔도 폴리곤을 다시 찍지 않아도 된다.

기준 프레임이 **보정 후**라는 점이 가장 위험한 항목이다. `RemapFrameSource`(:882)가 왜곡을 펴면 픽셀이 1080p/balance 0.5 기준 평균 44px, 최대 133px 이동한다. 보정 전 프레임에서 찍은 폴리곤을 쓰면 아무 에러 없이 그만큼 어긋난다.

## 5. 데이터 모델

### 5.1 `cameras` (신설)

기존 `ParkingZone`이 `BaseEntity`를 상속해 `created_at`/`updated_at`을 모두 갖는 관례를 따른다.

```sql
CREATE TABLE cameras
(
    camera_id          BIGINT       NOT NULL AUTO_INCREMENT,
    created_at         DATETIME(6)  NOT NULL,
    updated_at         DATETIME(6)  NOT NULL,
    camera_code        VARCHAR(30)  NOT NULL,
    floor              VARCHAR(20)  NULL,
    remap              BOOLEAN      NOT NULL DEFAULT FALSE,
    calibration_sha256 CHAR(16)     NULL,
    remap_balance      DECIMAL(8,6) NULL,
    status             ENUM ('ACTIVE','INACTIVE') NOT NULL DEFAULT 'ACTIVE',

    CONSTRAINT pk_cameras PRIMARY KEY (camera_id),
    CONSTRAINT uk_cameras_camera_code UNIQUE (camera_code),
    CONSTRAINT ck_cameras_remap_fields CHECK (
        (remap = FALSE AND calibration_sha256 IS NULL AND remap_balance IS NULL) OR
        (remap = TRUE  AND calibration_sha256 IS NOT NULL AND remap_balance IS NOT NULL)
    )
) ENGINE = InnoDB
  DEFAULT CHARSET = utf8mb4;
```

- `camera_code` — Jetson이 쿼리 파라미터로 보내는 식별자. 예: `CAM-B1-01`
- `calibration_sha256` — `calibration_fingerprint`가 만드는 `hexdigest()[:16]`(:866)이므로 16자 고정
- `remap_balance` — `round(float(balance), 6)`(:869)에 맞춰 소수점 6자리
- `ck_cameras_remap_fields` — 지문의 두 가지 유효 형태(`remap=false` 단독, 또는 세 필드 모두 채움)만 허용해 반쪽짜리 지문 저장을 막는다

### 5.2 `parking_zones` 변경

```sql
-- 1단계: 새 값 추가 (기존 EV_CHARGING 행을 살려둔 채)
ALTER TABLE parking_zones
    MODIFY zone_type ENUM ('GENERAL','DISABLED','EV_FAST','EV_SLOW',
                           'AISLE','ENTRY_EXIT','EV_CHARGING') NULL;

-- 2단계: 기존 데이터 이관
UPDATE parking_zones SET zone_type = 'EV_SLOW' WHERE zone_type = 'EV_CHARGING';

-- 3단계: 구 값 제거 + 카메라 연결
ALTER TABLE parking_zones
    MODIFY zone_type ENUM ('GENERAL','DISABLED','EV_FAST','EV_SLOW',
                           'AISLE','ENTRY_EXIT') NULL,
    ADD COLUMN camera_id BIGINT NULL AFTER zone_number,
    ADD CONSTRAINT fk_parking_zones_camera
        FOREIGN KEY (camera_id) REFERENCES cameras (camera_id);
```

`EV_CHARGING` 제거를 3단계로 나눈 이유: 한 번의 `MODIFY`로 값을 없애면 기존 `EV_CHARGING` 행이 있을 때 실패한다.

`EV_SLOW`를 이관 기본값으로 택한 근거 — 급속/완속을 구분할 정보가 기존 데이터에 없다. 완속으로 잡으면 허용시간이 길게 매겨져 **오탐이 아니라 미탐** 쪽으로 틀린다. 잘못된 위반 통보보다 안전한 방향이다.

`camera_id`를 NULL 허용으로 두는 이유는 기존 행에 채울 값이 없기 때문이다. 다만 `GET /api/hw/parking-zones`는 `cameraCode`로 필터하므로 **`camera_id`가 NULL인 행은 어떤 카메라에도 반환되지 않는다.** 즉 마이그레이션 이전에 수동 등록된 구역 행이 있다면 시드 POST로 다시 등록해야 Jetson에 전달된다. 마이그레이션 시 해당 행 수를 로그로 남긴다.

### 5.3 `geometry_data` 의미 확정

ERD의 현재 주석은 "polygon 또는 좌표 JSON"(ERD.md:73)으로 열려 있다. 이를 **정규화 폴리곤 정점 배열 하나**로 좁힌다:

```json
[[0.10,0.20],[0.28,0.20],[0.28,0.55],[0.10,0.55]]
```

zone_type과 컬럼 의미의 대응:

| | `AISLE` / `ENTRY_EXIT` | `GENERAL` / `DISABLED` | `EV_FAST` / `EV_SLOW` |
|---|---|---|---|
| `allowed_minutes` | 항상 NULL | NULL 허용 | **필수** (FR-EV-009) |
| `parking_sessions.zone_id` 참조 | 안 됨 | 됨 | 됨 |

`AISLE`/`ENTRY_EXIT`는 차를 세우는 칸이 아니라 위반 판정용 참조 도형이다. AI 코드도 이를 구분한다 — `_SPOT_ZONE_TYPES`(:309), `IGNORED_ZONE_TYPES_FOR_PARKING`(:86). 위 표의 두 규칙은 DB가 강제하지 못하므로 애플리케이션 검증으로 막는다(§11 한계 2).

## 6. API 계약

### 6.1 `POST /internal/zones`

- 인증: `X-Internal-API-Key` (API 명세서 26행이 내부 호출에 쓰는 헤더)
- 호출 주체: 관리자/시드 스크립트

요청 바디는 **카메라 1대 단위**다. 지문이 카메라 속성이라 그래야 하고, 부수 효과로 `--capture-frame`이 남기는 provenance 사이드카(§7)와 모양이 같아져 붙여넣기가 된다.

```json
{
  "cameraCode": "CAM-B1-01",
  "floor": "B1",
  "calibration": {
    "remap": true,
    "calibrationSha256": "a1b2c3d4e5f60718",
    "balance": 0.5
  },
  "zones": [
    {
      "zoneNumber": "GEN-01",
      "zoneType": "GENERAL",
      "allowedMinutes": null,
      "polygon": [[0.10,0.20],[0.28,0.20],[0.28,0.55],[0.10,0.55]]
    },
    {
      "zoneNumber": "AISLE-01",
      "zoneType": "AISLE",
      "allowedMinutes": null,
      "polygon": [[0.30,0.10],[0.70,0.10],[0.70,0.90],[0.30,0.90]]
    }
  ]
}
```

**멱등 upsert이며 전체 삭제가 아니다.** 캘리브레이션은 그 카메라의 폴리곤 전체를 한 세트로 만들어내므로 "통째로 교체"가 자연스럽지만, 행을 삭제하면 `parking_sessions.zone_id` FK를 물고 있는 진행 중 주차 세션이 깨진다.

`(camera_id, zone_number)` 기준 처리:

| 페이로드 | DB | 처리 |
|---|---|---|
| 있음 | 있음 | UPDATE — `geometry_data`, `zone_type`, `allowed_minutes` 덮어씀, `status='ACTIVE'` |
| 있음 | 없음 | INSERT |
| 없음 | 있음 | `status='INACTIVE'` — 행은 남긴다 |

V1에 이미 존재하면서 쓰이지 않던 `status ENUM('ACTIVE','INACTIVE')` 컬럼이 여기서 쓰임을 갖는다. FK가 깨지지 않고, 이력이 남고, 같은 요청을 반복해도 결과가 같다.

`camera_code`가 없으면 `cameras` 행을 새로 만든다(시드 편의). 이미 있으면 `calibration`/`floor`를 갱신한다.

주의: `zone_number`는 V1에서 **전역 UNIQUE**이며 카메라별이 아니다. 다른 카메라 소속인 `zone_number`가 페이로드에 오면 소속을 조용히 옮기지 않고 `409`로 거부한다.

검증 규칙은 `NormalizedPolygon.__post_init__`(:106-115)을 서버로 옮긴 것이다 — 정점 3개 이상, 좌표 전부 유한하고 0~1 범위. 여기서 막아야 잘못된 좌표가 DB에 앉지 않는다. 추가로 §5.3 표의 `allowed_minutes` 규칙을 강제한다.

응답:

```json
{
  "httpStatus": "OK", "isSuccess": true, "message": "요청에 성공했습니다.", "code": 200,
  "result": {
    "cameraCode": "CAM-B1-01",
    "created": 2, "updated": 0, "deactivated": 0,
    "zones": [
      { "zoneId": 12, "zoneNumber": "GEN-01" },
      { "zoneId": 13, "zoneNumber": "AISLE-01" }
    ]
  }
}
```

### 6.2 `GET /api/hw/parking-zones?cameraCode=CAM-B1-01`

- 인증: `X-HW-API-Key` (API 명세서 20행 그대로)
- 호출 주체: Jetson

기존 `ApiResponse<T>` 래퍼를 사용한다.

```json
{
  "httpStatus": "OK", "isSuccess": true, "message": "요청에 성공했습니다.", "code": 200,
  "result": {
    "cameraCode": "CAM-B1-01",
    "calibration": {
      "remap": true,
      "calibrationSha256": "a1b2c3d4e5f60718",
      "balance": 0.5
    },
    "zones": [
      {
        "zoneId": 12,
        "zoneNumber": "GEN-01",
        "zoneType": "GENERAL",
        "allowedMinutes": null,
        "polygon": [[0.10,0.20],[0.28,0.20],[0.28,0.55],[0.10,0.55]]
      }
    ]
  }
}
```

- `status='ACTIVE'`이고 `geometry_data`가 non-null인 구역만 반환한다
- 카메라가 없거나 `INACTIVE`면 `404` (`CAMERA_NOT_FOUND`)
- `balance`는 **JSON 숫자**로 직렬화한다. 문자열(`"0.500000"`)로 나가면 §7 비교가 깨진다

## 7. 지문 검증 규칙

지문이 막는 실패는 "폴리곤을 찍은 좌표계 ≠ 추론이 도는 좌표계"다. Jetson은 자기 현재 좌표계(`--calibration` + `--remap-balance`)를 알지만, DB 폴리곤이 어느 좌표계에서 찍혔는지는 등록한 사람만 안다. 그래서 그 값이 폴리곤과 함께 서버에 저장되어야 한다.

### 7.1 생성 경로

`--capture-frame PATH`(:1113)는 프레임 저장과 함께 `PATH.provenance.json` 사이드카를 남긴다(:1249):

```json
{ "calibration": { "remap": true, "calibrationSha256": "a1b2c3d4e5f60718", "balance": 0.5 } }
```

이 `calibration` 객체를 §6.1 POST 바디에 그대로 붙여넣는 것이 정규 절차다.

### 7.2 dict 동등성 비교를 정규화 비교로 교체

`verify_zone_calibration`은 현재 `recorded != expected`로 dict를 통째로 비교한다(:1279). 지문이 로컬 파일에만 있을 때는 문제가 없었으나, JSON과 MySQL `DECIMAL`을 왕복하면 두 군데서 깨진다:

1. `remap=false`일 때 `calibration_fingerprint`는 `{"remap": False}` **한 키만** 반환한다(:864). 서버가 `{"remap": false, "calibrationSha256": null, "balance": null}`로 직렬화하면 키 개수가 달라 항상 불일치 → 정상 상황에서 기동 거부
2. `balance`가 `DECIMAL(8,6)`을 거쳐 `0.500000`이 되어도 JSON 숫자면 파싱 시 `0.5`가 되지만, 문자열로 직렬화되면 불일치

따라서 필드 단위 정규화 후 비교한다:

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

`calibration_fingerprint`(:855)의 출력 키도 와이어 포맷(camelCase)으로 통일해 사이드카·POST 바디·GET 응답·비교 로직이 모두 한 형태를 쓰게 한다.

### 7.3 검증 시점

`--zones-file`/캐시/서버 응답 어느 경로로 구역을 얻었든, `ZoneRegistry` 구성 직후 한 번 검증한다. 불일치면 `BaselineError`로 기동을 거부한다(기존 :1279 동작 유지).

지문이 아예 없는 페이로드는 경고 후 통과시킨다(:1271-1278의 기존 호환 동작 유지).

## 8. Jetson 기동·동기화 생명주기

```
1. --zones-file 지정?  → 그 파일 사용, GET 생략 (개발 / --self-test / 오프라인)
2. GET /api/hw/parking-zones?cameraCode=<--camera-code>
3. 지문 검증 (§7)
4. ZoneRegistry 구성
```

응답 종류에 따라 폴백을 다르게 한다. "서버가 아프다"와 "서버가 없다고 확정 답변했다"는 다르게 다뤄야 한다.

| 상황 | 처리 | 근거 |
|---|---|---|
| `200` | 캐시 파일 갱신 후 사용 | — |
| 네트워크 오류 / 타임아웃 / `5xx` | 캐시 있으면 경고 후 사용, 없으면 거부 | 백엔드 장애가 현장 감지 중단으로 번지면 안 된다 |
| `401` / `403` | 즉시 거부 | 설정 오류. 조용히 캐시로 도는 것이 더 나쁘다 |
| `404` | 즉시 거부 | 서버가 "이 카메라 구역 없음"을 확정 답변했다. 옛 캐시로 도는 것은 위험하다 |
| 지문 불일치 | 즉시 거부 | §7.3 |
| 구역 0개 | 즉시 거부 | `ZoneRegistry.from_file` 기존 동작(:256-257) |

캐시 파일은 응답 `result` **원문 그대로** 저장한다. 그래서 `--zones-file`, 캐시, 서버 응답이 모두 동일 포맷이고 파서가 하나로 유지된다.

구역 정의를 변경한 뒤에는 Jetson 재시작이 정규 절차다. 재캘리브레이션은 사람이 현장에서 프레임을 다시 뜨고 좌표를 다시 찍는 계획된 작업이므로, 그 끝에 재시작 한 번이 병목이 아니다.

### 8.1 신설 CLI 인자

| 인자 | 기본값 | 용도 |
|---|---|---|
| `--camera-code` | 없음 | GET 쿼리 파라미터. 서버 GET 경로를 쓸 때만 필수 |
| `--zones-url` | 없음 | 백엔드 베이스 URL (예: `http://backend:8080`) |
| `--zones-api-key` | 환경변수 `KIDDO_HW_API_KEY` | `X-HW-API-Key` 헤더 값. CLI 인자로 주면 환경변수를 덮어쓴다 |
| `--zones-cache` | `~/.cache/kiddo-parking/zones-<cameraCode>.json` | 캐시 파일 경로 |

`--zones-file`(:1120)은 유지한다. 현 zone 테스트와 `--self-test`가 전부 파일 기반이라 제거하면 테스트가 무너진다. 우선순위는 `--zones-file` > 서버 GET > 캐시 > 거부.

`--run`의 인자 요구 조건:

- `--zones-file`을 주면 `--camera-code`/`--zones-url`/`--zones-api-key`는 불필요하다 (GET을 생략하므로)
- `--zones-file`이 없으면 세 인자 모두 필수다. 하나라도 빠지면 `BaselineError`로 기동을 거부한다 — 기존 `validate_args`(:1183-1187)가 `--zones-file` 누락을 막던 방식과 같다

## 9. AI 쪽 코드 변경

| 대상 | 변경 |
|---|---|
| `ParkingZone`(:230) | `zone_id`가 `str` → `int`, `zone_number: str` 필드 신설 |
| `ViolationEvent`(:425) | `zone_id`가 `int \| None`, 로그용 `zone_number: str \| None` 추가 |
| `_parse_zone`(:261) | camelCase 키 읽기 (`zoneId`, `zoneNumber`, `zoneType`, `polygon`) |
| `calibration_fingerprint`(:855) | 출력 키를 와이어 포맷(camelCase)으로 통일 |
| `verify_zone_calibration`(:1261) | `normalize_fingerprint` 경유 비교로 교체 (§7.2) |
| `ZoneRegistry`(:239) | 서버 GET·캐시 경로 추가 |

`--zones-file` 포맷을 서버 응답 `result` 객체와 동일하게 통일한다. 현재 로컬 파일은 snake_case(`zone_id`/`zone_type`)이지만 캐시 파일이 곧 서버 응답이므로 두 포맷을 유지하면 파서가 둘로 갈린다. 기존 zone 테스트 픽스처를 새 포맷으로 옮기는 기계적 작업이 따라온다.

**갱신(2026-07-30) — 로컬 파일의 `zoneId` 출처**: 위 통일에는 빈틈이 있었다. GET 응답 `result`의 `zoneId`(§6.2)는 DB가 AUTO_INCREMENT로 발급하는데, POST 바디(§6.1)에는 `zoneId`가 없다. 따라서 POST를 한 번도 하지 않은 상태에서 만든 로컬 파일은 `zoneId`를 받아올 곳이 없다.

**결정**: 로컬 파일은 `zoneId`를 1부터 순번으로 발급하고 최상위에 `"source": "local"`을 넣어 서버 발급이 아님을 표시한다. 이 값은 로컬 판정에서 구역 식별에만 쓰이고 백엔드로 나가지 않는다. §6.1의 시드 POST 바디는 이 파일에서 `zoneId`와 `source`를 뺀 것이라 간단한 변환으로 파생된다. 서버가 발급한 `zoneId`는 이후 GET 응답이 캐시를 덮어쓸 때 자연히 반영된다.

**이관 완료(2026-07-30)**: 이 표의 AI 쪽 항목 중 `_parse_zone` camelCase, `ParkingZone.zone_id` int + `zone_number`, `ViolationEvent` 필드, `calibration_fingerprint` 와이어 포맷, `normalize_fingerprint` + `verify_zone_calibration` 교체는 **Jira 371에서 이미 구현했다**(`feature/ai/371-zone-format-migration`). 남은 항목은 `ZoneRegistry`의 서버 GET·캐시 경로뿐이며, 이는 백엔드 엔드포인트가 생긴 뒤다.

Jetson→백엔드 페이로드는 `zoneId`만 사용한다(결정 4). `zoneNumber`는 로그와 관리자 화면 전용이다.

## 10. 에러 코드

기존 `BusinessException` + `GlobalExceptionHandler` 관례를 따르고, `ErrorCode` enum(`common/exception/ErrorCode.java`)에 아래를 추가한다. 기존 `DUPLICATE_PLATE_NUMBER` 같은 도메인별 구체 코드 스타일에 맞춘다.

| 코드 | HTTP | 상황 |
|---|---|---|
| `CAMERA_NOT_FOUND` | 404 | `cameraCode`가 없거나 `INACTIVE` |
| `ZONE_POLYGON_INVALID` | 400 | 정점 3개 미만, 좌표 0~1 밖, 비유한값 |
| `ZONE_NUMBER_OWNED_BY_OTHER_CAMERA` | 409 | 전역 UNIQUE인 `zone_number`가 타 카메라 소속 |
| `ZONE_ALLOWED_MINUTES_REQUIRED` | 400 | `EV_FAST`/`EV_SLOW`에 누락 |
| `ZONE_ALLOWED_MINUTES_NOT_ALLOWED` | 400 | `AISLE`/`ENTRY_EXIT`에 값이 있음 |
| `CALIBRATION_FIELDS_INCONSISTENT` | 400 | `remap` 플래그와 sha/balance 조합 불일치 |

## 11. 테스트 계획

### 11.1 AI (pytest)

`ai/training/tests/test_zone_calibration_provenance.py`(현재 9개 케이스)를 확장한다.

- **지문 정규화 비교** — §7.2 함정의 회귀 테스트
  - `{"remap": false}` vs `{"remap": false, "calibrationSha256": null, "balance": null}` → 동등
  - `0.5` vs `0.500000` → 동등
  - sha 불일치 / balance 불일치 → 거부
- **새 포맷 파서** — camelCase 읽기, `zone_id`가 int, `zone_number` 보존
- **동기화 폴백** — fake HTTP 클라이언트로 §8 표의 6행 전부
- **기존 zone 테스트 픽스처 이관** — 새 포맷으로 (기계적)

### 11.2 백엔드 (JUnit)

- **upsert 멱등성** — 같은 요청 2회: 1회차 `created`, 2회차 `updated`, 총 행 수 동일
- **INACTIVE 처리** — 페이로드에서 뺀 zone이 `INACTIVE`가 되고 행은 남아 있음
- **폴리곤 검증 경계값** — 정점 2개, `1.0000001`, `"NaN"`
- **타 카메라 소속 `zone_number`** → 409
- **GET 직렬화** — `balance`가 JSON 숫자로 나옴(문자열 아님). §6.2 규정 방어
- **GET 필터링** — `INACTIVE` 구역과 `geometry_data` NULL 구역 제외
- **V2 마이그레이션** — `EV_CHARGING` 행이 존재하는 DB에서 `EV_SLOW` 이관 후 ENUM 축소 성공

## 12. 알려진 한계와 후속 과제

1. **지문은 보정 설정 변경만 감지하고 카메라 물리 이동은 잡지 못한다.** `calibration_fingerprint`는 calibration 파일 바이트의 SHA와 `balance`만 해싱하므로, 카메라가 흔들려 시야가 틀어진 경우 지문은 그대로다. 폴리곤이 어긋난 채 아무 에러 없이 동작하며 증상은 위반 오탐 증가로 서서히 나타난다. 현재 이 위험은 AI 설계 §121의 운영 안내 문장으로만 관리되고 코드 방어가 없다. → **별도 후속 스펙으로 티켓 발행**(기준 프레임 대비 특징점 정합 검사 등)

2. **`parking_sessions.zone_id`가 `AISLE`/`ENTRY_EXIT` 행을 가리키는 것을 DB가 막지 못한다.** `allowed_minutes` NULL 규칙도 마찬가지다. 한 테이블에 6종을 담은 선택의 대가이며 애플리케이션 검증으로 강제한다.

3. ~~**폴리곤 좌표 찍기는 수동이다.**~~ **해소됨(2026-07-30)** — `ai/tracking/annotate_zones.py`가 보정 프레임에서 마우스 클릭으로 폴리곤을 찍어 정규화 좌표와 지문을 담은 zones 파일을 생성한다. 프레임을 `VideoFileFrameSource` + `RemapFrameSource`로 뽑으므로 추론과 좌표계가 **같은 코드 경로로** 보장된다(§4의 "기준 프레임은 보정 후"라는 요건을 사람의 주의력이 아니라 구조로 지킨다). 남은 수동 단계는 구역 종류·번호·허용시간 입력뿐이다. 상세는 [파일럿 영상 리플레이 검증 설계](./2026-07-30-pilot-video-replay-validation-design.md) §5를 보라.

4. **카메라 1대 전제.** 스키마와 API는 다중 카메라를 지원하지만 실제 검증은 1대로만 이뤄진다.

## 13. 구현 순서

순서 4~5는 백엔드와 독립적이라 **먼저 완료했다**(Jira 371). 나머지는 남은 순서 그대로다.

1. `V2__zone_geometry.sql` + `Camera` 엔티티 + `ParkingZoneType` enum 확장
2. `POST /internal/zones` (검증 포함)
3. `GET /api/hw/parking-zones`
4. ~~AI 쪽: `normalize_fingerprint` + `verify_zone_calibration` 교체~~ — **완료 (371)**
5. ~~AI 쪽: `ParkingZone`/`ViolationEvent` 필드 변경 + 파서 포맷 통일 + 픽스처 이관~~ — **완료 (371)**
6. AI 쪽: 서버 GET·캐시 경로 + 신설 CLI 인자 (§8.1)
7. 실제 카메라 설치 후 `annotate_zones.py`로 좌표 산출 → 시드 POST (§12 한계 3 갱신 반영)

**319(EV_OVERSTAY)와의 관계**: 371이 `_parse_zone` 본문을 바꿨으므로 미머지 상태인 319는 리베이스가 필요하다. 371은 인식하지 못하는 `allowedMinutes` 키를 파서가 무시하도록 전방 호환으로 만들어 뒀으니, 319는 그 키의 파싱과 양수 검증만 얹으면 된다.
