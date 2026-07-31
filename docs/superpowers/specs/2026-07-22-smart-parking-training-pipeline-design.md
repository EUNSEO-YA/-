# 스마트 주차장 AI 학습 파이프라인 설계 (AI1)

진행 상태: 설계 확정 (v1 — YOLO 계열 범위) · 2026-07-24 개정: 번호판 검출 모델을 YOLOv8n-pose(4코너 keypoint)로 변경 — [AI 설계 §1.1](./2026-07-22-smart-parking-ai-design.md#11-개정-번호판-검출-모델--yolov8n-pose-2026-07-24) 참조

관련 문서: [AI 파트 설계](./2026-07-22-smart-parking-ai-design.md) §3(데이터/학습 파이프라인), §9(팀 역할 매핑), §11.1(학습 도구), §11.6(MLOps 적용 범위)

## 0. 설계 범위 및 전제

- AI 파트 설계 문서 §9 기준 **AI1(데이터/학습 총괄)** 담당 영역 중 **YOLO 계열 학습 프레임워크**(차량 탐지, 번호판 검출)를 다룬다.
- **PaddleOCR 파인튜닝은 이번 범위에서 제외**하고 2단계 작업으로 미룬다.
- **모델 경량화·변환(ONNX/TensorRT, AI 설계 §11.2)은 AI2/AI3 담당**이므로 이 파이프라인의 산출물은 학습된 `.pt` 가중치까지다.
- 실제 라벨링된 데이터(AI Hub 공개 데이터셋이든 현장 촬영·CVAT 라벨링 데이터든)가 아직 없다. 따라서 파이프라인은 **데이터 경로를 설정값으로만 교체하면 실데이터로 전환**되도록 설계하고, 지금은 스모크테스트용 샘플/합성 데이터로 파이프라인 동작만 검증한다.
- 차량 탐지와 번호판 검출은 서로 다른 장비(Jetson 천장 카메라 / Raspberry Pi 게이트 카메라)에서 서로 다른 입력을 처리하는 **별개의 단일 클래스 YOLO 모델**이며(AI 설계 §1, §2), 같은 학습 스크립트를 설정만 바꿔 공유한다. 단, **번호판 검출은 원근 왜곡 보정을 위해 task가 다르다** — 차량 탐지는 일반 detect(bbox), 번호판 검출은 pose(4코너 keypoint)다(AI 설계 §1.1). Ultralytics `YOLO()`는 로드하는 가중치 파일(`yolov8n.pt` vs `yolov8n-pose.pt`)로 task를 자동 판별하므로 `train_yolo.py` 자체는 두 task를 분기 없이 그대로 처리한다 — 다만 `data.yaml`에 pose 전용 필드(`kpt_shape`)가 추가된다(§2, §4).
- 모델 크기(yolov8s / yolov8m 등)를 바꿔가며 실험하는 것을 전제로, 학습 스크립트는 CLI로 모델 크기를 오버라이드할 수 있게 한다.

## 1. 디렉터리 구조

```
ai-training/
  README.md
  requirements.txt
  configs/
    yolo_vehicle.yaml
    yolo_plate.yaml
  data/
    README.md                     # 실데이터 투입 방법 안내
    samples/
      vehicle/                     # coco8 기반 스모크테스트 (자동 다운로드)
      plate/                        # 합성 더미 데이터
  scripts/
    train_yolo.py                  # 공통 학습 스크립트
    make_plate_smoke_dataset.py    # 번호판용 더미 데이터 생성
  runs/                            # 학습 산출물 (gitignore 대상)
```

## 2. Config 스키마

각 모델의 config는 데이터 경로·하이퍼파라미터·W&B 프로젝트명·모델 식별자를 담는 자체 YAML이다(Ultralytics 표준 `data.yaml`은 이 config가 가리키는 하위 파일).

```yaml
# configs/yolo_vehicle.yaml
model_name: vehicle_detector
base_model: yolov8s.pt             # 기본값 — 실험 시 --base-model로 교체
data: data/samples/vehicle/data.yaml
epochs: 50
imgsz: 640
batch: 16
device: ""                          # "" = 자동 선택
project: smart-parking-ai            # W&B 프로젝트명
```

`configs/yolo_plate.yaml`은 스키마는 동일하되 값이 다음과 같이 다르다(2026-07-24 개정, AI 설계 §1.1):

```yaml
# configs/yolo_plate.yaml
model_name: plate_detector
base_model: yolov8n-pose.pt        # detect가 아닌 pose 계열 — 4코너 keypoint 학습
data: data/samples/plate/data.yaml  # kpt_shape: [4, 2] 포함 (아래 §4)
epochs: 50
imgsz: 640
batch: 16
device: ""
project: smart-parking-ai
```

**주의**: 모델 크기 실험(`--base-model` 오버라이드) 시에도 pose 계열끼리만 교체해야 한다(`yolov8n-pose.pt` ↔ `yolov8s-pose.pt`). plain detect 계열(`yolov8s.pt`)로 바꾸면 `data.yaml`의 `kpt_shape`와 태스크가 맞지 않아 학습이 실패한다.

**실데이터 전환**: `data:` 경로만 실데이터 위치로 바꾸면 되고 스크립트·스키마는 그대로 유지된다.

**모델 크기 실험**: config를 사이즈별로 복제하지 않고, CLI 오버라이드로 처리한다.

```
python scripts/train_yolo.py --config configs/yolo_vehicle.yaml --base-model yolov8s.pt
python scripts/train_yolo.py --config configs/yolo_vehicle.yaml --base-model yolov8m.pt
```

`--base-model`이 주어지면 config의 `base_model` 값을 덮어쓴다. 동일한 방식으로 `--batch`, `--epochs`도 오버라이드 가능하다(예: m 모델은 메모리를 더 쓰므로 배치 크기 조정 필요 시).

## 3. `train_yolo.py` 동작

**CLI 인터페이스**

```
python scripts/train_yolo.py --config configs/yolo_vehicle.yaml \
    [--base-model yolov8s.pt] [--batch 16] [--epochs 50] [--version <수동 지정>]
```

**처리 흐름**

1. config YAML 로드 → CLI 오버라이드 적용
2. `modelVersion` 생성: `{model_name}-{base_model_stem}-{timestamp}` (예: `vehicle_detector-yolov8s-20260722-143200`). `--version`을 주면 그 값을 그대로 사용한다.
3. `wandb.init(project=config.project, name=modelVersion, config={전체 하이퍼파라미터})` — Ultralytics는 활성 W&B run이 있으면 학습 중 메트릭·샘플 이미지를 자동으로 그 run에 로깅한다(별도 콜백 코드 불필요).
4. `YOLO(base_model).train(data=config.data, epochs=..., imgsz=..., batch=..., device=..., project="runs/train", name=modelVersion)`
5. 학습 종료 후 `runs/train/{modelVersion}/weights/best.pt` 옆에 `model_meta.json` 기록:

   ```json
   {
     "model_name": "vehicle_detector",
     "model_version": "vehicle_detector-yolov8s-20260722-143200",
     "base_model": "yolov8s.pt",
     "dataset": "data/samples/vehicle/data.yaml",
     "hyperparams": { "epochs": 50, "imgsz": 640, "batch": 16 },
     "metrics": { "mAP50": 0.0, "mAP50-95": 0.0 },
     "commit_hash": "3f3e4b2",
     "trained_at": "2026-07-22T14:32:00"
   }
   ```

   - `commit_hash`는 `git rev-parse --short HEAD`로 best-effort 조회한다. git 저장소가 아니거나 커밋이 없으면 `"unknown"`으로 기록한다(저장소 상태에 좌우되지 않도록 학습 자체는 실패하지 않는다).
   - 이 메타데이터는 AI 설계 §4의 FR-AI-006(추론 결과에 `modelVersion` 포함)과 연결되며, 이후 엣지 배포 시 "이 가중치가 어떤 코드 상태·설정으로 학습됐는지" 추적하는 근거로 쓰인다.
6. `wandb.finish()`. 마지막에 `best.pt` 경로와 `modelVersion`을 stdout에 출력해 다른 스크립트가 이어받기 쉽게 한다.

## 4. 스모크테스트 데이터 전략

실데이터가 없는 현재 단계에서 파이프라인이 에러 없이 끝까지 도는지만 검증하는 것이 목적이며, 정확도 검증 용도가 아니다.

- **차량 탐지**: Ultralytics가 기본 제공하는 `coco8.yaml`(이미지 8장, `car`/`truck` 등 차량 관련 클래스 포함)을 사용한다. 최초 실행 시 Ultralytics가 자동 다운로드하므로 별도 스크립트가 필요 없다.
- **번호판 검출**: 공개 데이터셋에 해당 클래스가 없으므로 `scripts/make_plate_smoke_dataset.py`가 임의 색상 배경 이미지 몇 장과 무작위 위치의 사각형 라벨(`class 0: plate`)을 생성한다. 2026-07-24 개정으로 pose 태스크가 됐으므로, 라벨에 **사각형의 4개 코너 좌표를 keypoint로 함께 기록**한다 — 합성 데이터라 사각형을 그릴 때 이미 코너 좌표를 알고 있어 추가 연산 없이 그대로 쓴다. `data.yaml`에는 `kpt_shape: [4, 2]`(코너 4개, 각 x/y)를 명시한다. README에 "학습 루프 동작 검증용, 정확도 무의미"임을 명시한다.
- 두 경우 모두 `configs/*.yaml`의 `data:` 값만 실데이터 경로로 바꾸면 전환되며 스크립트 변경은 필요 없다.

## 5. 범위 제외 사항

- **모델 경량화·변환**(ONNX/TensorRT) — AI2/AI3 담당(AI 설계 §11.2)
- **PaddleOCR 파인튜닝** — 2단계 작업
- **Git 브랜치/커밋 전략** — 팀 협업 규칙(`docs/Git & Jira.md`) 적용 범위와 시점은 별도로 결정 예정이며 이 설계 문서의 범위가 아니다.

## 6. 향후 결정 필요 사항

- 실데이터 확보 시점 및 형식(AI Hub 변환 vs CVAT export) — 확정되면 `data/README.md`에 변환 절차 추가
- PaddleOCR 학습 파이프라인 착수 시점과 이번 구조와의 통합 방식
- yolov8s vs yolov8m 실험 결과에 따른 엣지 배포용 최종 모델 크기 선정 기준(정확도 대비 Jetson 추론 지연) — 차량 탐지 모델 기준
- yolov8n-pose vs yolov8s-pose 실험 결과에 따른 Pi 배포용 번호판 검출 모델 크기 선정 기준(정확도 대비 Pi CPU 추론 지연, AI 설계 §1.1)
- 번호판 원근보정(warp) 단계를 AI1(학습 파이프라인 산출물에 포함) vs AI3(OCR 전처리) 중 어느 쪽 코드베이스에 둘지 확정 필요(AI 설계 §10)
