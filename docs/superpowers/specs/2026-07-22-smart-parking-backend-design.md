# 스마트 주차장 백엔드 아키텍처 설계

진행 상태: 설계 완료 (구현 계획 단계로 전환 예정)

관련 문서: [MVP 기능 명세](../../MVP%20기능%20명세.md)

## 0. 설계 범위 및 전제

- 이번 설계는 **백엔드(API 명세 + 서버 설계 + MSA 설계) + 엣지-서버 연동 방식**을 다룬다.
- Jetson 엣지 장치(OCR, 카메라 트래킹, 위반 판별 AI)의 내부 로직은 별도 모듈로 가정하고, 엣지가 보내는 구조화된 이벤트를 받아 처리하는 지점부터 설계한다.
- 프론트엔드 범위: MVP는 입주민 앱만 개발. 관리사무소 관제 화면(5.1)은 후순위.
- 대상 MVP 흐름: `MVP 기능 명세.md`의 "6. MVP 범위" 12단계 흐름 전체.

## 1. 기술 스택 결정

| 항목 | 결정 | 비고 |
|---|---|---|
| 백엔드 프레임워크 | Spring Boot + Spring Cloud (일부) | MSA 표준 도구(Gateway) 활용, 관계형 데이터 처리에 강점 |
| 서비스 개수 | **3개** (User/Vehicle, Detection, MoveRequest) | 백엔드 인원이 2명으로 확정되어(AI 4 / 백엔드 2 / 프론트 1) MoveRequest·Notification을 하나의 서비스로 통합. 두 서비스는 원래 순차 파이프라인(요청 생성→알림 발송)으로 강결합되어 있어 통합에 따른 설계 손실이 적음 |
| 배포/인프라 | AWS + Docker/K8s | K8s의 내장 서비스 디스커버리(Service/DNS) 활용 |
| 서비스 디스커버리 | **Eureka 미사용** — K8s Service/DNS로 대체 | 별도 인프라 없이 서비스명으로 호출 가능, 운영 부담 최소화 |
| 중앙 설정 관리 | **Config Server 미사용** — 서비스별 `application.yml` + 환경변수(K8s ConfigMap/Secret) | 서비스 4개 규모에서 별도 Config Server 구축 비용이 이점보다 큼 |
| 엣지-서버 프로토콜 | **MQTT** (EMQX/Mosquitto 브로커) | 카메라/엣지 노드의 이벤트 발행에 적합한 IoT 표준 프로토콜 |
| 서비스 간 메시징 | **RabbitMQ** (Kafka 대비) | 현재 이벤트 흐름은 병렬 팬아웃이 아닌 순차 파이프라인(감지→요청→알림)이라 큐 기반이 더 적합. Kafka의 고처리량/리플레이는 MVP 규모에 과함. 반복위반 이력 분석·관제 대시보드가 필요해지면(MVP 이후) 재검토 |
| 푸시 알림 | FCM (Firebase Cloud Messaging) | 백그라운드 앱에도 도달해야 하므로 대체 불가한 표준 방식 |
| API 게이트웨이 | Spring Cloud Gateway | 외부(앱) 단일 진입점 + JWT 인증 공통 처리 |
| DB | 공용 MySQL 인스턴스, 서비스별 스키마 분리 | 정규 MSA(서비스별 DB 완전 분리) 대신 절충안 채택. 서비스 간 데이터는 REST 조회만 허용, 직접 테이블 접근 금지 |

## 2. 전체 아키텍처

```
[Jetson 엣지 장치] --MQTT(publish)--> [EMQX/Mosquitto 브로커]
                                              │
                                    (MQTT 구독)
                                              ▼
                                    [Detection Service] --이벤트 발행--> [RabbitMQ]
                                                                           │
        ┌───────────────────┬──────────────────────────────────────────┤
        ▼                   ▼                                          ▼
 [User/Vehicle Service] [MoveRequest Service (알림 포함)]            (구독)
        ▲                   │      │
        │                   │      └──FCM──> [입주민 앱]
        └──REST(K8s DNS)────┘

[입주민 앱] ──HTTPS──> [Spring Cloud Gateway] ──K8s Service 라우팅──> 각 서비스
```

### 핵심 흐름 (MVP 12단계 매핑)

1. Jetson이 번호판 인식/위반 감지 결과를 MQTT로 발행
2. **Detection Service**가 구독 → User/Vehicle Service REST 조회(등록 차량 소유자 확인) → 위반 유형 판정(주차선 침범/이중주차/구역외주차/장애인구역/전기차구역) → RabbitMQ에 `violation.detected` 이벤트 발행 + 현장 경고등/음성 트리거 명령을 엣지로 전송
3. **MoveRequest Service**가 이벤트 구독 → 이동요청 생성 → (같은 서비스 내부에서) FCM으로 차량 소유자에게 비공개 푸시 발송 (이름/연락처 노출 없음)
4. 차주 응답(즉시/5분/10분/어려움/이미이동)은 Gateway 경유 REST 호출로 MoveRequest Service에 저장
5. 예정 시간 경과 후 재확인(엣지 재조회 또는 스케줄 잡) → 미이동 시 재알림, 반복 시 관리자 전달용 데이터 적재(화면은 후순위)

## 3. 서비스별 책임 및 데이터 모델

DB는 공용 MySQL 인스턴스, 서비스별 스키마로 분리. 서비스 간 데이터가 필요하면 REST 호출만 사용(직접 테이블 접근 금지).

### 3.1 User/Vehicle Service

**책임**: 입주민/세대/차량 등록, 장애인·전기차 등록 차량 관리, 번호판→소유자 조회(개인정보 비공개 유지)

| 테이블 | 주요 컬럼 |
|---|---|
| `household` (세대) | id, dong, ho |
| `resident` (입주민) | id, household_id, name, phone, app_user_id — *name/phone은 다른 서비스에 절대 노출 안 함* |
| `vehicle` (차량) | id, plate_number, resident_id, is_disabled_registered, is_ev, registered_at |

### 3.2 Detection Service

**책임**: MQTT로 엣지 이벤트 수신, 구역 마스터 관리, 위반 유형 판정, 현장 경고등/음성 트리거

| 테이블 | 주요 컬럼 |
|---|---|
| `parking_zone` (구역) | id, zone_code, zone_type(NORMAL/DISABLED/EV_FAST/EV_SLOW/NO_PARKING/AISLE), camera_device_id, boundary_polygon(영상 좌표계 폴리곤, JSON), allowed_duration_seconds |
| `detection_event` (원본 이벤트) | id, edge_device_id, zone_id, plate_number, image_url, detected_at |
| `violation_case` (위반 판정) | id, detection_event_id, vehicle_id, zone_id, violation_type, severity, status, first_detected_at, duration_seconds, evidence_photo_url |
| `warning_trigger_log` (경고 이력) | id, violation_case_id, trigger_type(LIGHT/SOUND), triggered_at |

`vehicle_id`는 User/Vehicle Service REST 조회 결과를 캐싱한 값(FK 아님, 서비스 간 비정규화).

`boundary_polygon`은 특정 카메라(`camera_device_id`)의 영상 좌표계 기준으로 주차면·통행로·전용구역 경계를 나타내는 좌표 배열이다. 카메라가 천장 고정형이라 매 프레임 탐지 대신 **설치 시 관리자가 1회 등록**하는 캘리브레이션 데이터이며, 엣지가 위반 판정 시 이 폴리곤과 차량 바운딩박스의 겹침을 계산한다(상세는 [AI 파트 설계 §5.0](./2026-07-22-smart-parking-ai-design.md#50-주차면구역-캘리브레이션-실시간-탐지-아님)).

`violation_case.status`에는 `UNREGISTERED`(진짜 미등록 차량 — MVP 명세 4.1에 따라 관리사무소 관제 대상으로 분류, `vehicle_id` 없이 종결)와 `LOOKUP_FAILED`(User/Vehicle Service 일시 장애로 조회 실패 — 재시도 대상)를 구분해서 둔다. 전자는 이동요청을 생성하지 않고(알림 보낼 차주가 없음), 후자만 [§6.2](#62-서비스-간-동기-rest-호출)의 재시도 대상이 된다.

세 번째로 `PLATE_UNMATCHED`(입차 게이트에서 인식한 번호판을 천장 카메라의 track_id와 매칭하지 못해 번호판 자체를 모르는 경우)가 있다 — 애초에 조회할 번호가 없으므로 User/Vehicle Service를 호출하지 않고 곧바로 이 상태로 종결한다. 관제 처리(이동요청 미생성, 관리사무소 확인 대상)는 `UNREGISTERED`와 동일하지만, 원인이 다르므로 상태값을 분리해 이후 원인별 통계·개선에 활용한다([AI 파트 설계 §2.2](./2026-07-22-smart-parking-ai-design.md#22-입차-트래킹-매칭)).

### 3.3 MoveRequest Service (알림 포함)

**책임**: 이동요청 생성/응답 처리, 이행 확인 스케줄링, 반복 미이행 기록, FCM 발송, 디바이스 토큰 관리

원래 MoveRequest/Notification으로 분리 설계했으나(§1 참조), 두 책임이 "요청 생성 → 알림 발송"으로 강결합된 순차 흐름이라 통합. 서비스 내부에서는 모듈(패키지) 단위로 `moverequest`/`notification` 책임을 분리해 향후 재분리가 쉽도록 유지한다.

| 테이블 | 주요 컬럼 |
|---|---|
| `move_request` (이동요청) | id, violation_case_id, vehicle_id, requester_type(RESIDENT/SYSTEM), status, urgency, created_at |
| `move_request_response` (차주 응답) | id, move_request_id, response_type(즉시/5분/10분/어려움/이미이동), expected_move_at, responded_at |
| `recheck_log` (재확인) | id, move_request_id, checked_at, vehicle_still_present |
| `device_token` | id, resident_id, fcm_token, platform, updated_at |
| `notification_log` | id, resident_id, type(MOVE_REQUEST/ZONE_WARNING/RECHECK_REMINDER), payload_json, sent_at, read_at |

`status` 값: `PENDING`→`RESPONDED`→`MOVED`(종료) 또는 `NOT_MOVED`→`RENOTIFIED`/`ESCALATED`(관리자 전달, 데이터만 적재 — 관제화면은 후순위)

## 4. API 명세

REST API는 **입주민 앱용(Gateway 경유, JWT 인증)**과 **서비스 간 내부 호출(K8s 내부 네트워크)**로 구분한다. 비동기 이벤트(RabbitMQ)와 엣지 연동(MQTT) 계약도 함께 정의한다. 각 표의 **관련 기능** 열은 `MVP 기능 명세.md`의 어느 기능(4.1~4.5)에 해당하는지를, 본문의 FR-ID는 `요구사항 정의서.md`의 세부 항목을 가리킨다.

### 4.0 공통 규칙

- **Base URL**: Gateway 단일 진입점 (예: `https://api.parking.example.com`)
- **인증**: `Authorization: Bearer {accessToken}` — `/api/auth/login`, `/api/auth/refresh` 제외 전체 필수. 검증 실패 시 401 `UNAUTHORIZED`, 권한 부족 시 403 `FORBIDDEN`(FR-AUTH-004/007)
- **Content-Type**: `application/json; charset=utf-8`
- **날짜/시간**: ISO-8601 UTC (예: `2026-07-22T10:00:00Z`)
- **목록 페이지네이션**: 공통 쿼리 `page`(0-base, 기본 0), `size`(기본 20, 최대 100). 응답 포맷: `{ "content": [...], "page": 0, "size": 20, "totalElements": 3 }`
- **차량번호 마스킹**(NFR-SEC-008): 본인 소유가 아닌 차량번호가 응답에 포함될 경우 서버가 일부 마스킹(`12가**34`) 후 반환
- **에러 포맷**: [§6.5](#65-공통-에러-응답-포맷-gateway-레벨-표준화) 공통 스키마 사용. 엔드포인트별 에러 코드는 각 항목에 명시

### 4.1 User/Vehicle Service

| Method | Path | 설명 | 호출 주체 | 관련 기능 |
|---|---|---|---|---|
| POST | `/api/auth/login` | 입주민 로그인, JWT 발급 | 앱 | 계정 인증(요구사항정의서 3.1) — 모든 기능 사용의 전제조건 |
| POST | `/api/auth/refresh` | 토큰 갱신 | 앱 | 계정 인증(요구사항정의서 3.1) — 로그인 상태 유지 |
| POST | `/api/vehicles` | 차량 등록(번호+세대 연결) | 앱 | **MVP 명세 4.1 입주민 차량 등록** — "입주민이 앱에서 차량 번호 입력" |
| GET | `/api/vehicles/me` | 내 차량 목록 조회 | 앱 | **MVP 명세 4.1 입주민 차량 등록** — 등록 차량 조회 |
| PUT | `/api/vehicles/{id}` | 차량 정보 수정 | 앱 | **MVP 명세 4.1 입주민 차량 등록** — 등록 정보 정정 |
| DELETE | `/api/vehicles/{id}` | 차량 삭제 | 앱 | **MVP 명세 4.1 입주민 차량 등록** — 차량 매각/이사 등으로 등록 해제 |
| GET | `/internal/vehicles/by-plate/{plateNumber}` | 번호판→소유자 조회 (name/phone 제외) | Detection/MoveRequest 서비스 | **MVP 명세 4.1** "번호판 인식 시 등록 차량 소유자 조회" 단계 — 4.2 불편주차감지·4.4 장애인구역·4.5 전기차구역이 공통으로 의존하는 조회 지점 |

**POST /api/auth/login** — FR-AUTH-001. 인증 불필요. 로그인 성공 시 access/refresh 토큰을 발급하고, 계정 정보가 틀리면 401(`INVALID_CREDENTIALS`)을 반환한다.
> 요구사항 정의서 8번 "기존 입주민 앱 인증 시스템과의 연동 방식"이 미확정 상태다. 확정 전까지는 자체 계정(loginId/password) 로그인으로 구현하고, 연동 방식이 정해지면 `POST /api/auth/exchange`(외부 SSO 토큰을 검증해 자체 JWT로 교환)를 추가하는 것으로 대체 여지를 남긴다.

**POST /api/auth/refresh** — FR-AUTH-005/006. refreshToken으로 새 accessToken을 재발급하며, refreshToken마저 만료됐으면 401(`INVALID_REFRESH_TOKEN`)로 재로그인을 요구한다.

**POST /api/vehicles** — FR-VEH-001, FR-VEH-002. 세대당 1대(요구사항 정의서 2.1 메모) 제약이 있어, 번호 형식 오류·중복 등록·세대당 대수 초과 시 각각 오류를 반환한다.

**GET /api/vehicles/me** — FR-VEH-003. 내 차량 목록을 조회한다.

**PUT /api/vehicles/{id}** / **DELETE /api/vehicles/{id}** — FR-VEH-004/005. 소유자 본인(`vehicle.resident_id == JWT residentId`)만 가능하며, 아니면 403(`NOT_OWNER`)이다.

**GET /internal/vehicles/by-plate/{plateNumber}** — FR-VEH-006/007. 내부 전용(Gateway 미노출). 등록된 차량이면 소유자 식별자(residentId 등)를 반환하고, 없으면 404를 반환하며 호출한 서비스가 이를 `UNREGISTERED`로 매핑한다([§3.2](#32-detection-service), [§6.2](#62-서비스-간-동기-rest-호출)).

### 4.2 Detection Service

| Method | Path | 설명 | 호출 주체 | 관련 기능 |
|---|---|---|---|---|
| POST | `/internal/zones` | 주차구역 마스터 등록(초기 세팅용) | 관리자/시드 | **MVP 명세 4.4/4.5** 운영 준비 — 장애인·전기차 구역을 시스템에 등록해야 판별이 가능 |
| GET | `/api/violations/{id}` | 위반 상세 조회 | 앱(내 차량 관련 시) | **MVP 명세 4.2 불편·얌체 주차 감지** — 감지된 위반 사건의 상세(위치·유형·사진) 확인 |
| MQTT 구독 | `edge/{deviceId}/detection` | 엣지→서버: 인식/판정 이벤트 수신 | Jetson | **MVP 명세 4.2/4.4/4.5** 처리과정의 "카메라 감지 → 번호판 인식" 단계 — 모든 위반 판별 흐름의 시작점 |
| MQTT 발행 | `edge/{deviceId}/command` | 서버→엣지: 경고등/음성 명령 | Detection Service | **MVP 명세 4.4/4.5의 "현장 경고"** — "경고등 점등", "안내 음성 출력" |

**POST /internal/zones** — FR-DIS-001, FR-EV-001. 구역 코드, 유형(`NORMAL | DISABLED | EV_FAST | EV_SLOW | NO_PARKING | AISLE`), 소속 카메라, 영상 좌표계 폴리곤(`boundary_polygon`)을 등록하며, EV 구역은 급속/완속별 허용시간(FR-EV-009)도 함께 설정한다. 이 등록은 실시간 감지가 아니라 카메라 설치 시 1회 수행하는 캘리브레이션이다([AI 파트 설계 §5.0](./2026-07-22-smart-parking-ai-design.md#50-주차면구역-캘리브레이션-실시간-탐지-아님)).

**GET /api/violations/{id}** — FR-PARK-009. 본인 차량 관련 건만 조회 가능(그 외 403). 위반 유형은 `LINE_VIOLATION | MULTI_SPOT | DOUBLE_PARK | NO_PARKING_ZONE | AISLE_BLOCK | DISABLED_ZONE | EV_ZONE` 중 하나로 분류된다.

**MQTT edge/{deviceId}/detection (구독)** — FR-AI-001~006, FR-PARK-001~008. QoS 1. 번호판 인식이 실패한 경우 해당 필드는 비워서 전달해 미등록 차량과 구분한다(FR-AI-005). 각 이벤트에는 [§6.1](#61-엣지--서버-mqtt)의 멱등키가 포함된다.

**MQTT edge/{deviceId}/command (발행)** — FR-DEV-001/002. 경고등 점등/소등, 안내 음성 출력 명령을 엣지로 보낸다. FR-DEV-003(과도한 반복 경고 방지)에 따라 동일 구역+차량 조합은 최소 발행 간격(예: 60초)을 둔다.

### 4.3 MoveRequest Service (알림 포함)

| Method | Path | 설명 | 호출 주체 | 관련 기능 |
|---|---|---|---|---|
| POST | `/api/move-requests` | 이동요청 생성 (`requesterType`: RESIDENT/SYSTEM) | 앱 / Detection Service | **MVP 명세 4.3 비공개 차량 이동 요청** — 처리과정 1단계 "입주민이 촬영하거나 관제 감지 내역 선택" |
| GET | `/api/move-requests/me` | 이동요청 목록 조회 (`?role=requester\|owner`) | 앱 | **MVP 명세 4.3** — 처리과정 6단계 "요청자에게 응답 상태 전달" / 요구사항정의서 2.1 "이동 요청 응답" |
| GET | `/api/move-requests/{id}` | 이동요청 상세 | 앱 | **MVP 명세 4.3** — 요청 1건의 상세 진행 상황 |
| POST | `/api/move-requests/{id}/response` | 차주 응답 등록 | 앱(차주) | **MVP 명세 4.3** — 처리과정 5단계 "차량 소유자가 이동 예정 시간 선택" |
| DELETE | `/api/move-requests/{id}` | 요청 취소(처리 전) | 앱(요청자) | 요구사항정의서 FR-REQ-013 "잘못 등록한 요청 취소" |
| POST | `/api/notifications/tokens` | FCM 토큰 등록/갱신 | 앱 | 알림 관리(요구사항정의서 3.9) — 4.2~4.5 전체 기능이 공유하는 푸시 알림 채널 등록 |
| GET | `/api/notifications/me` | 알림 목록 조회 | 앱 | 알림 관리(요구사항정의서 3.9) — 과거 알림(위반 안내, 이동요청 등) 이력 확인 |
| PATCH | `/api/notifications/{id}/read` | 읽음 처리 | 앱 | 알림 관리(요구사항정의서 3.9) |

**POST /api/move-requests** — FR-REQ-001~003. `requesterType`이 `RESIDENT`(입주민 수동 신고)이면 사진·위치·유형·설명·긴급도를 입력받아 서버가 내부적으로 번호판→소유자 조회를 수행하고, `SYSTEM`(자동 감지)이면 Detection Service가 위반 사건 ID만 넘겨 생성한다. 등록 차량을 못 찾으면 404, 동일 차량에 이미 처리 중인 요청이 있으면 새 요청 대신 기존 요청으로 통합한다(FR-REQ-012, 409).

**GET /api/move-requests/me?role=requester|owner** — FR-REQ-006(요청자 뷰), FR-REQ-005/007(차주 뷰).
- `role=requester`: 내가 보낸/시스템이 내 신고로 생성한 요청 — 차주 개인정보 없이 상태·예정시간만
- `role=owner`: 내 차량에 접수된 요청 — 사유·사진·위치·요청시각 포함(FR-REQ-003), 요청자 개인정보 없음(FR-REQ-004)

**GET /api/move-requests/{id}** — 위와 동일한 뷰 분기. 응답 스키마에 차주/요청자 이름·연락처 필드 자체가 존재하지 않음([§5.3](#53-개인정보-비공개-원칙-구현)).

**POST /api/move-requests/{id}/response** — FR-REQ-005/007. 차주 본인(`vehicle.resident_id == JWT residentId`)만 가능하며, "즉시 이동/5분 이내/10분 이내/이동 어려움/이미 이동" 중 하나를 선택해 등록한다. 본인 차량이 아니면 403, 이미 응답한 요청이면 409.

**DELETE /api/move-requests/{id}** — FR-REQ-013. 요청자 본인이 `status == PENDING`일 때만 취소 가능하며, 이미 처리(응답·완료)된 요청은 409를 반환한다.

**POST /api/notifications/tokens** — FCM 토큰을 `residentId` + `platform` 기준으로 등록/갱신(upsert)한다.

**GET /api/notifications/me** — FR-NOTI-004/005. 과거 알림을 페이지네이션으로 조회한다.

**PATCH /api/notifications/{id}/read** — FR-NOTI-004. 알림을 읽음 처리한다.

### 4.4 비동기 이벤트 계약 (RabbitMQ, exchange: `parking.events`)

| Routing Key | 발행 | 구독 | Payload 핵심 |
|---|---|---|---|
| `violation.detected` | Detection Service | MoveRequest Service | violationCaseId, vehicleId, zoneId, violationType, severity, evidencePhotoUrl |

이동요청 생성→알림 발송은 같은 서비스 내부 호출(메서드 호출 또는 Spring 애플리케이션 이벤트)로 처리하므로 별도 큐 계약이 필요 없다. 향후 서비스가 재분리되면 `moverequest.created`/`moverequest.responded`/`moverequest.escalated` 라우팅 키로 다시 분리 가능하도록 내부 이벤트 이름은 동일하게 유지한다.

### 4.5 공통 에러 코드 레지스트리

| 코드 | HTTP | 사용처 |
|---|---|---|
| `UNAUTHORIZED` | 401 | 모든 서비스 (JWT 누락/만료) |
| `FORBIDDEN` | 403 | 모든 서비스 (권한 없음, 소유자 불일치) |
| `INVALID_CREDENTIALS` | 401 | 4.1 로그인 |
| `INVALID_REFRESH_TOKEN` | 401 | 4.1 토큰 갱신 |
| `INVALID_PLATE_FORMAT` | 400 | 4.1 차량 등록/수정 |
| `DUPLICATE_VEHICLE` | 409 | 4.1 차량 등록 (FR-VEH-002) |
| `HOUSEHOLD_VEHICLE_LIMIT_EXCEEDED` | 409 | 4.1 차량 등록 |
| `VEHICLE_NOT_FOUND` | 404 | 4.1, 4.3 |
| `NOT_OWNER` / `NOT_VEHICLE_OWNER` | 403 | 4.1, 4.3 |
| `DUPLICATE_ACTIVE_REQUEST` | 409 | 4.3 이동요청 생성 (FR-REQ-012) |
| `ALREADY_RESPONDED` | 409 | 4.3 차주 응답 |
| `ALREADY_PROCESSED` | 409 | 4.3 요청 취소 (FR-REQ-013) |

## 5. 인증/보안

### 5.1 입주민 인증 흐름 (JWT)

```
[앱] --로그인(id/pw or 소셜)--> [User/Vehicle Service] --JWT(access+refresh) 발급--> [앱]
[앱] --Authorization: Bearer {access}--> [Gateway] --검증 후 X-Resident-Id 헤더 주입--> [각 서비스]
```

- **Gateway가 JWT 서명을 1차 검증**하고, 통과하면 페이로드의 `residentId`를 `X-Resident-Id` 헤더로 변환해 하위 서비스에 전달한다. 하위 서비스는 이 헤더를 신뢰하고 재검증하지 않는다(클러스터 내부 트래픽만 허용되는 전제).
- Access Token 유효시간 30분, Refresh Token 2주 — 만료 시 `/api/auth/refresh` 호출.
- JWT claim: `residentId`, `householdId`. Role은 MVP엔 `RESIDENT` 고정, 추후 관제화면용 `ADMIN` role 추가 여지만 남겨둔다.

### 5.2 서비스 간 내부 API 보호

- `/internal/**` 경로는 **Gateway가 라우팅하지 않음** — 외부(앱)에서 절대 도달 불가, K8s 클러스터 내부 네트워크에서만 서비스 간 직접 호출.
- 엣지 장치(Jetson) → MQTT 브로커 연결은 **디바이스별 계정(client ID + 비밀번호 또는 클라이언트 인증서)**으로 인증 — 위조된 감지 이벤트로 허위 위반 신고가 발생하는 것을 방지한다.

### 5.3 개인정보 비공개 원칙 구현

MVP 명세 4.1/4.3의 "차량 소유자 이름·연락처 비공개" 요구사항을 API 레벨에서 강제한다.

- `User/Vehicle Service`는 `name`, `phone`을 **어떤 API 응답에도 포함하지 않는다** — `/internal/vehicles/by-plate`도 `residentId`(내부 식별자)만 반환하고, 이 값을 다시 이름으로 역조회할 수 있는 API 자체가 존재하지 않는다.
- `MoveRequest Service`는 `residentId`를 불투명 참조값으로만 저장한다 — FCM 발송 시에도 서버가 저장한 디바이스 토큰으로 발송할 뿐, 앱 화면에는 차주 이름이 아닌 "차량 소유자"로만 표시한다.
- 요청자용 이동요청 조회(`GET /api/move-requests/{id}`)는 응답 상태·예정 이동시간만 노출하며, 차주 식별 정보 필드는 응답 스키마에 존재하지 않는다.

### 5.4 증거 사진 저장

- 위반/신고 사진은 S3(비공개 버킷)에 저장, API는 **Pre-signed URL**(단기 유효)만 발급한다 — URL 유출 시에도 장시간 접근이 불가능하다.

## 6. 에러 처리 및 재시도 정책

### 6.1 엣지 → 서버 (MQTT)

- QoS 1 이상 사용 — 최소 한 번 전달 보장. 네트워크 단절 시 엣지 장치가 로컬 버퍼링 후 재전송(엣지 측 구현 계약).
- Detection Service는 `detection_event`에 idempotency key(엣지가 부여한 이벤트 UUID)로 **멱등 처리** — 중복 수신되어도 위반 케이스가 중복 생성되지 않도록 한다.

### 6.2 서비스 간 동기 REST 호출

Detection Service → User/Vehicle Service 조회처럼 서비스 간 동기 호출에는 **Resilience4j**(Retry + Circuit Breaker)를 적용한다.

- 재시도 2~3회(짧은 backoff) 후에도 실패하면 circuit open.
- **Fallback 정책**: User/Vehicle Service 장애(타임아웃/5xx)로 조회 자체가 실패한 경우에도 위반 감지는 유실시키지 않는다 — `violation_case.status = LOOKUP_FAILED`로 저장하고, 이후 재시도 잡이 재조회한다(404 정상 응답으로 확인된 진짜 미등록 차량은 `UNREGISTERED`로 별도 처리, [§3.2](#32-detection-service) 참조). 단 장애인/전기차 구역은 **등록 확인이 안 되면(LOOKUP_FAILED 또는 UNREGISTERED 모두) 일반 차량으로 간주해 현장 경고를 우선 트리거**한다(오탐 감수, 미조치보다 안전 우선).

### 6.3 RabbitMQ 이벤트 처리

- Consumer 처리 실패 시 재시도(3회, exponential backoff) → 최종 실패 시 **Dead Letter Queue**로 이동 + 로그 알림(관제화면 없는 MVP 단계에선 서버 로그/Slack 알림 정도로 최소화).
- 재확인(recheck) 스케줄링은 RabbitMQ의 TTL+DLX를 이용한 지연 큐로 구현한다 (차주가 선택한 `expectedMoveAt` 시점에 맞춰 재확인 이벤트 발행).

### 6.4 FCM 발송 실패

- 토큰이 `NotRegistered`/`InvalidToken` 응답이면 **해당 `device_token`을 즉시 비활성화**하고 재발송을 시도하지 않는다.
- 일시적 실패(타임아웃 등)는 재시도 큐(3회) 처리, 최종 실패 시 `notification_log.status = FAILED`로 기록한다 — 이후 "차주가 응답을 안 한 것"과 "알림 자체가 전달 안 된 것"을 구분하는 데 사용한다(반복 위반 판단 시 오판 방지).

### 6.5 공통 에러 응답 포맷 (Gateway 레벨 표준화)

```json
{
  "code": "VEHICLE_NOT_FOUND",
  "message": "등록된 차량 정보를 찾을 수 없습니다.",
  "timestamp": "2026-07-22T10:00:00Z"
}
```

## 7. MVP 이후 확장 지점 (설계에 반영된 여지)

- **관리사무소 관제 화면**: `violation_case`, `move_request` 상태 데이터가 이미 적재되므로 조회 API만 추가하면 됨.
- **반복 위반 차량 관리(5.5)**: `move_request.status`/`recheck_log` 이력을 집계하는 배치/조회 기능만 추가하면 됨.
- **Kafka 전환**: 이벤트 소비자가 늘어나거나(관제 대시보드 실시간 구독 등) 이력 리플레이가 필요해지면 RabbitMQ에서 Kafka로 전환 검토.
- **ADMIN Role**: JWT claim 구조에 이미 여지를 남겨둠.
