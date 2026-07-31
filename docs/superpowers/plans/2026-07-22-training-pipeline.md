# YOLO 학습 파이프라인 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 차량 탐지·번호판 검출 YOLO 모델을 위한 공통 학습 스크립트(`train_yolo.py`)와 지원 라이브러리(설정 로딩, 모델 버전 태깅, 메타데이터 기록, 스모크테스트 데이터 생성)를 구축한다.

**Architecture:** 얇은 CLI 스크립트(`scripts/train_yolo.py`, `scripts/make_plate_smoke_dataset.py`)가 테스트 가능한 라이브러리 패키지(`pipeline/`)의 순수 함수들을 호출하는 구조. Ultralytics YOLO 학습 호출과 W&B 연동만 모킹 불가능한 외부 경계이며, 나머지 로직(설정 병합, 버전 문자열 생성, git 커밋 해시 조회, 메타데이터 JSON 작성, 합성 데이터 생성)은 전부 단위 테스트로 검증한다.

**Tech Stack:** Python, Ultralytics(YOLO), Weights & Biases(wandb), PyYAML, Pillow, pytest

## Global Constraints

- Python 3.9+ (`from __future__ import annotations`으로 `X | None` 타입 힌트 사용)
- 의존성 최소 버전: `ultralytics>=8.3.0`, `wandb>=0.17.0`, `pyyaml>=6.0`, `pillow>=10.0`, `pytest>=8.0` (`ai-training/requirements.txt`)
- 커밋 메시지는 `docs/Git & Jira.md` 규칙을 따른다: `<type>(<module>): <description>`, 이 작업의 모듈은 `ai`
- Task 1~5의 단위 테스트는 네트워크 호출·실제 모델 학습을 하지 않는다 — `ultralytics.YOLO`와 `wandb`는 목(mock) 처리하고, git 관련 테스트는 `tmp_path`에 별도 저장소를 만들어 검증한다
- 모델 경량화/변환(ONNX·TensorRT)과 PaddleOCR 파인튜닝은 이 계획의 범위 밖이다(설계 문서 §5)

---

## 파일 구조

```
ai-training/
  requirements.txt
  configs/
    yolo_vehicle.yaml
    yolo_plate.yaml
  pipeline/
    __init__.py
    config.py          # load_config
    versioning.py       # generate_model_version, get_commit_hash
    metadata.py         # write_model_meta
    smoke_data.py        # generate_plate_smoke_dataset
  scripts/
    train_yolo.py
    make_plate_smoke_dataset.py
  data/
    README.md
    samples/
      plate/            # make_plate_smoke_dataset.py 실행 산출물
  tests/
    conftest.py
    test_config.py
    test_versioning.py
    test_metadata.py
    test_smoke_data.py
    test_train_yolo_cli.py
  runs/                 # 학습 산출물 (.gitignore 대상, 이 계획에서는 생성 안 함)
```

---

### Task 1: 프로젝트 스캐폴딩 + 설정(config) 로더

**Files:**
- Create: `ai-training/requirements.txt`
- Create: `ai-training/pipeline/__init__.py`
- Create: `ai-training/pipeline/config.py`
- Create: `ai-training/tests/conftest.py`
- Create: `ai-training/tests/test_config.py`

**Interfaces:**
- Produces: `pipeline.config.load_config(config_path: str, overrides: dict | None = None) -> dict` — 반환 dict는 최소 `model_name, base_model, data, epochs, imgsz, batch, project, device` 키를 포함한다. `device`가 config에 없으면 `""`로 채워진다. `overrides`의 값이 `None`이 아닌 항목만 config를 덮어쓴다. 필수 키(`model_name, base_model, data, epochs, imgsz, batch, project`) 누락 시 `ValueError`.

- [ ] **Step 1: requirements.txt 작성**

`ai-training/requirements.txt`:
```
ultralytics>=8.3.0
wandb>=0.17.0
pyyaml>=6.0
pillow>=10.0
pytest>=8.0
```

- [ ] **Step 2: 패키지 초기화 및 conftest 작성**

`ai-training/pipeline/__init__.py`:
```python
```
(빈 파일 — 패키지 마커)

`ai-training/tests/conftest.py`:
```python
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
sys.path.insert(0, str(ROOT))
sys.path.insert(0, str(ROOT / "scripts"))
```

- [ ] **Step 3: 실패하는 테스트 작성**

`ai-training/tests/test_config.py`:
```python
import yaml
import pytest
from pipeline.config import load_config


def _write_config(tmp_path, overrides=None):
    config = {
        "model_name": "vehicle_detector",
        "base_model": "yolov8s.pt",
        "data": "coco8.yaml",
        "epochs": 50,
        "imgsz": 640,
        "batch": 16,
        "project": "smart-parking-ai",
    }
    if overrides:
        config.update(overrides)
    config_file = tmp_path / "config.yaml"
    config_file.write_text(yaml.safe_dump(config))
    return config_file


def test_load_config_reads_yaml_and_defaults_device(tmp_path):
    config_file = _write_config(tmp_path)

    config = load_config(str(config_file))

    assert config["model_name"] == "vehicle_detector"
    assert config["base_model"] == "yolov8s.pt"
    assert config["device"] == ""


def test_load_config_applies_non_none_overrides_only(tmp_path):
    config_file = _write_config(tmp_path)

    config = load_config(str(config_file), overrides={"base_model": "yolov8m.pt", "epochs": None})

    assert config["base_model"] == "yolov8m.pt"
    assert config["epochs"] == 50


def test_load_config_raises_on_missing_required_keys(tmp_path):
    config_file = tmp_path / "bad.yaml"
    config_file.write_text(yaml.safe_dump({"model_name": "x"}))

    with pytest.raises(ValueError, match="Missing required config keys"):
        load_config(str(config_file))
```

- [ ] **Step 4: 테스트 실행 → 실패 확인**

Run: `pytest ai-training/tests/test_config.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'pipeline.config'` (또는 `pipeline` 자체가 없음)

- [ ] **Step 5: 최소 구현 작성**

`ai-training/pipeline/config.py`:
```python
from __future__ import annotations
import yaml

REQUIRED_KEYS = ("model_name", "base_model", "data", "epochs", "imgsz", "batch", "project")


def load_config(config_path: str, overrides: dict | None = None) -> dict:
    with open(config_path, "r", encoding="utf-8") as f:
        config = yaml.safe_load(f)

    config.setdefault("device", "")

    missing = [key for key in REQUIRED_KEYS if key not in config]
    if missing:
        raise ValueError(f"Missing required config keys: {missing}")

    if overrides:
        for key, value in overrides.items():
            if value is not None:
                config[key] = value

    return config
```

- [ ] **Step 6: 테스트 실행 → 통과 확인**

Run: `pytest ai-training/tests/test_config.py -v`
Expected: PASS (3 passed)

- [ ] **Step 7: 커밋**

```bash
git add ai-training/requirements.txt ai-training/pipeline/__init__.py ai-training/pipeline/config.py ai-training/tests/conftest.py ai-training/tests/test_config.py
git commit -m "feat(ai): add training config loader"
```

---

### Task 2: 모델 버전 태깅 + git 커밋 해시 조회

**Files:**
- Create: `ai-training/pipeline/versioning.py`
- Create: `ai-training/tests/test_versioning.py`

**Interfaces:**
- Produces: `pipeline.versioning.generate_model_version(model_name: str, base_model: str, timestamp: datetime | None = None) -> str` — 형식 `{model_name}-{Path(base_model).stem}-{YYYYMMDD-HHMMSS}`
- Produces: `pipeline.versioning.get_commit_hash(cwd: str | None = None) -> str` — `git rev-parse --short HEAD` 성공 시 짧은 해시, 실패(git 저장소 아님/커밋 없음/git 미설치) 시 `"unknown"`

- [ ] **Step 1: 실패하는 테스트 작성**

`ai-training/tests/test_versioning.py`:
```python
import subprocess
from datetime import datetime
from pipeline.versioning import generate_model_version, get_commit_hash


def test_generate_model_version_format():
    ts = datetime(2026, 7, 22, 14, 32, 0)

    version = generate_model_version("vehicle_detector", "yolov8s.pt", timestamp=ts)

    assert version == "vehicle_detector-yolov8s-20260722-143200"


def test_get_commit_hash_returns_unknown_outside_git_repo(tmp_path):
    assert get_commit_hash(cwd=str(tmp_path)) == "unknown"


def test_get_commit_hash_returns_short_hash_inside_git_repo(tmp_path):
    subprocess.run(["git", "init"], cwd=tmp_path, check=True, capture_output=True)
    subprocess.run(["git", "config", "user.email", "test@example.com"], cwd=tmp_path, check=True, capture_output=True)
    subprocess.run(["git", "config", "user.name", "Test"], cwd=tmp_path, check=True, capture_output=True)
    (tmp_path / "file.txt").write_text("hello")
    subprocess.run(["git", "add", "file.txt"], cwd=tmp_path, check=True, capture_output=True)
    subprocess.run(["git", "commit", "-m", "init"], cwd=tmp_path, check=True, capture_output=True)

    commit_hash = get_commit_hash(cwd=str(tmp_path))

    assert commit_hash != "unknown"
    assert len(commit_hash) == 7
```

- [ ] **Step 2: 테스트 실행 → 실패 확인**

Run: `pytest ai-training/tests/test_versioning.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'pipeline.versioning'`

- [ ] **Step 3: 최소 구현 작성**

`ai-training/pipeline/versioning.py`:
```python
from __future__ import annotations
import subprocess
from datetime import datetime
from pathlib import Path


def generate_model_version(model_name: str, base_model: str, timestamp: datetime | None = None) -> str:
    ts = timestamp or datetime.now()
    base_model_stem = Path(base_model).stem
    return f"{model_name}-{base_model_stem}-{ts.strftime('%Y%m%d-%H%M%S')}"


def get_commit_hash(cwd: str | None = None) -> str:
    try:
        result = subprocess.run(
            ["git", "rev-parse", "--short", "HEAD"],
            cwd=cwd,
            capture_output=True,
            text=True,
            check=True,
        )
        return result.stdout.strip()
    except (subprocess.CalledProcessError, FileNotFoundError):
        return "unknown"
```

- [ ] **Step 4: 테스트 실행 → 통과 확인**

Run: `pytest ai-training/tests/test_versioning.py -v`
Expected: PASS (3 passed)

- [ ] **Step 5: 커밋**

```bash
git add ai-training/pipeline/versioning.py ai-training/tests/test_versioning.py
git commit -m "feat(ai): add model version tagging and commit hash lookup"
```

---

### Task 3: 학습 메타데이터(model_meta.json) 작성

**Files:**
- Create: `ai-training/pipeline/metadata.py`
- Create: `ai-training/tests/test_metadata.py`

**Interfaces:**
- Consumes: 없음 (독립 모듈, 호출자가 `model_version`·`commit_hash` 문자열을 직접 전달)
- Produces: `pipeline.metadata.write_model_meta(weights_dir: str, model_name: str, model_version: str, base_model: str, dataset: str, hyperparams: dict, metrics: dict, commit_hash: str, trained_at: datetime | None = None) -> str` — `{weights_dir}/model_meta.json` 경로에 JSON을 쓰고 그 경로 문자열을 반환

- [ ] **Step 1: 실패하는 테스트 작성**

`ai-training/tests/test_metadata.py`:
```python
import json
from datetime import datetime
from pipeline.metadata import write_model_meta


def test_write_model_meta_creates_expected_json(tmp_path):
    output_path = write_model_meta(
        weights_dir=str(tmp_path / "weights"),
        model_name="vehicle_detector",
        model_version="vehicle_detector-yolov8s-20260722-143200",
        base_model="yolov8s.pt",
        dataset="coco8.yaml",
        hyperparams={"epochs": 50, "imgsz": 640, "batch": 16},
        metrics={"mAP50": 0.5, "mAP50-95": 0.3},
        commit_hash="3f3e4b2",
        trained_at=datetime(2026, 7, 22, 14, 32, 0),
    )

    with open(output_path) as f:
        meta = json.load(f)

    assert meta["model_name"] == "vehicle_detector"
    assert meta["model_version"] == "vehicle_detector-yolov8s-20260722-143200"
    assert meta["commit_hash"] == "3f3e4b2"
    assert meta["trained_at"] == "2026-07-22T14:32:00"
    assert meta["metrics"]["mAP50"] == 0.5
    assert meta["hyperparams"]["batch"] == 16
```

- [ ] **Step 2: 테스트 실행 → 실패 확인**

Run: `pytest ai-training/tests/test_metadata.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'pipeline.metadata'`

- [ ] **Step 3: 최소 구현 작성**

`ai-training/pipeline/metadata.py`:
```python
from __future__ import annotations
import json
from datetime import datetime
from pathlib import Path


def write_model_meta(
    weights_dir: str,
    model_name: str,
    model_version: str,
    base_model: str,
    dataset: str,
    hyperparams: dict,
    metrics: dict,
    commit_hash: str,
    trained_at: datetime | None = None,
) -> str:
    ts = trained_at or datetime.now()
    meta = {
        "model_name": model_name,
        "model_version": model_version,
        "base_model": base_model,
        "dataset": dataset,
        "hyperparams": hyperparams,
        "metrics": metrics,
        "commit_hash": commit_hash,
        "trained_at": ts.isoformat(),
    }

    output_path = Path(weights_dir) / "model_meta.json"
    output_path.parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w", encoding="utf-8") as f:
        json.dump(meta, f, indent=2)

    return str(output_path)
```

- [ ] **Step 4: 테스트 실행 → 통과 확인**

Run: `pytest ai-training/tests/test_metadata.py -v`
Expected: PASS (1 passed)

- [ ] **Step 5: 커밋**

```bash
git add ai-training/pipeline/metadata.py ai-training/tests/test_metadata.py
git commit -m "feat(ai): add model_meta.json writer"
```

---

### Task 4: 번호판 스모크테스트 데이터 생성기

**Files:**
- Create: `ai-training/pipeline/smoke_data.py`
- Create: `ai-training/scripts/make_plate_smoke_dataset.py`
- Create: `ai-training/tests/test_smoke_data.py`

**Interfaces:**
- Produces: `pipeline.smoke_data.generate_plate_smoke_dataset(output_dir: str, num_images: int = 8, img_size: int = 320, seed: int = 0) -> str` — `{output_dir}/images/*.jpg`, `{output_dir}/labels/*.txt`(YOLO 포맷 `class cx cy w h`, 0~1 정규화), `{output_dir}/train.txt`, `{output_dir}/val.txt`, `{output_dir}/data.yaml`(`nc: 1`, `names: ["plate"]`)을 생성하고 `data.yaml` 경로를 반환
- Produces: CLI `python scripts/make_plate_smoke_dataset.py --output <dir> [--num-images 8] [--img-size 320] [--seed 0]`

- [ ] **Step 1: 실패하는 테스트 작성**

`ai-training/tests/test_smoke_data.py`:
```python
import yaml
from pipeline.smoke_data import generate_plate_smoke_dataset


def test_generate_plate_smoke_dataset_creates_expected_files(tmp_path):
    output_dir = tmp_path / "plate"

    data_yaml_path = generate_plate_smoke_dataset(str(output_dir), num_images=8, seed=0)

    images = sorted((output_dir / "images").glob("*.jpg"))
    labels = sorted((output_dir / "labels").glob("*.txt"))
    assert len(images) == 8
    assert len(labels) == 8

    with open(data_yaml_path) as f:
        data_yaml = yaml.safe_load(f)
    assert data_yaml["nc"] == 1
    assert data_yaml["names"] == ["plate"]


def test_generate_plate_smoke_dataset_label_format_is_valid_yolo(tmp_path):
    output_dir = tmp_path / "plate"

    generate_plate_smoke_dataset(str(output_dir), num_images=4, seed=1)

    label_file = output_dir / "labels" / "plate_000.txt"
    parts = label_file.read_text().strip().split()

    assert len(parts) == 5
    assert parts[0] == "0"
    for value in parts[1:]:
        assert 0.0 <= float(value) <= 1.0
```

- [ ] **Step 2: 테스트 실행 → 실패 확인**

Run: `pytest ai-training/tests/test_smoke_data.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'pipeline.smoke_data'`

- [ ] **Step 3: 최소 구현 작성**

`ai-training/pipeline/smoke_data.py`:
```python
from __future__ import annotations
import random
from pathlib import Path
import yaml
from PIL import Image, ImageDraw


def generate_plate_smoke_dataset(output_dir: str, num_images: int = 8, img_size: int = 320, seed: int = 0) -> str:
    rng = random.Random(seed)
    output_path = Path(output_dir)
    images_dir = output_path / "images"
    labels_dir = output_path / "labels"
    images_dir.mkdir(parents=True, exist_ok=True)
    labels_dir.mkdir(parents=True, exist_ok=True)

    num_val = max(1, num_images // 4)
    filenames = [f"plate_{i:03d}" for i in range(num_images)]

    for name in filenames:
        color = (rng.randint(0, 255), rng.randint(0, 255), rng.randint(0, 255))
        image = Image.new("RGB", (img_size, img_size), color=color)

        box_w = rng.randint(img_size // 6, img_size // 3)
        box_h = rng.randint(img_size // 10, img_size // 5)
        x0 = rng.randint(0, img_size - box_w)
        y0 = rng.randint(0, img_size - box_h)
        ImageDraw.Draw(image).rectangle([x0, y0, x0 + box_w, y0 + box_h], outline=(0, 0, 0))

        cx = (x0 + box_w / 2) / img_size
        cy = (y0 + box_h / 2) / img_size
        w = box_w / img_size
        h = box_h / img_size

        image.save(images_dir / f"{name}.jpg")
        (labels_dir / f"{name}.txt").write_text(f"0 {cx:.6f} {cy:.6f} {w:.6f} {h:.6f}\n")

    train_files = filenames[:-num_val]
    val_files = filenames[-num_val:]
    (output_path / "train.txt").write_text("\n".join(f"./images/{name}.jpg" for name in train_files) + "\n")
    (output_path / "val.txt").write_text("\n".join(f"./images/{name}.jpg" for name in val_files) + "\n")

    data_yaml = {
        "path": str(output_path.resolve()),
        "train": "train.txt",
        "val": "val.txt",
        "nc": 1,
        "names": ["plate"],
    }
    data_yaml_path = output_path / "data.yaml"
    with open(data_yaml_path, "w", encoding="utf-8") as f:
        yaml.safe_dump(data_yaml, f)

    return str(data_yaml_path)
```

`ai-training/scripts/make_plate_smoke_dataset.py`:
```python
from __future__ import annotations
import argparse
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

from pipeline.smoke_data import generate_plate_smoke_dataset


def main() -> None:
    parser = argparse.ArgumentParser(description="Generate a synthetic plate-detection smoke test dataset")
    parser.add_argument("--output", default="data/samples/plate")
    parser.add_argument("--num-images", type=int, default=8)
    parser.add_argument("--img-size", type=int, default=320)
    parser.add_argument("--seed", type=int, default=0)
    args = parser.parse_args()

    data_yaml_path = generate_plate_smoke_dataset(
        output_dir=args.output,
        num_images=args.num_images,
        img_size=args.img_size,
        seed=args.seed,
    )
    print(data_yaml_path)


if __name__ == "__main__":
    main()
```

- [ ] **Step 4: 테스트 실행 → 통과 확인**

Run: `pytest ai-training/tests/test_smoke_data.py -v`
Expected: PASS (2 passed)

- [ ] **Step 5: 커밋**

```bash
git add ai-training/pipeline/smoke_data.py ai-training/scripts/make_plate_smoke_dataset.py ai-training/tests/test_smoke_data.py
git commit -m "feat(ai): add plate smoke-test dataset generator"
```

---

### Task 5: `train_yolo.py` CLI 오케스트레이션

**Files:**
- Create: `ai-training/scripts/train_yolo.py`
- Create: `ai-training/configs/yolo_vehicle.yaml`
- Create: `ai-training/configs/yolo_plate.yaml`
- Create: `ai-training/tests/test_train_yolo_cli.py`

**Interfaces:**
- Consumes: `pipeline.config.load_config` (Task 1), `pipeline.versioning.generate_model_version` / `get_commit_hash` (Task 2), `pipeline.metadata.write_model_meta` (Task 3)
- Produces: `train_yolo.build_arg_parser() -> argparse.ArgumentParser`; `train_yolo.run_training(config_path: str, base_model: str | None = None, batch: int | None = None, epochs: int | None = None, version: str | None = None) -> dict` — 반환 dict는 `{"model_version": str, "best_weights": str, "meta_path": str}`

- [ ] **Step 1: 실패하는 테스트 작성**

`ai-training/tests/test_train_yolo_cli.py`:
```python
from pathlib import Path
from unittest.mock import MagicMock, patch
from train_yolo import build_arg_parser, run_training


def test_build_arg_parser_parses_required_and_optional_args():
    parser = build_arg_parser()

    args = parser.parse_args(["--config", "configs/yolo_vehicle.yaml", "--base-model", "yolov8m.pt"])

    assert args.config == "configs/yolo_vehicle.yaml"
    assert args.base_model == "yolov8m.pt"
    assert args.epochs is None
    assert args.version is None


def test_run_training_orchestrates_config_train_and_metadata(tmp_path, monkeypatch):
    config_file = tmp_path / "yolo_vehicle.yaml"
    config_file.write_text(
        "model_name: vehicle_detector\n"
        "base_model: yolov8s.pt\n"
        "data: coco8.yaml\n"
        "epochs: 1\n"
        "imgsz: 640\n"
        "batch: 16\n"
        "project: smart-parking-ai\n"
    )
    monkeypatch.chdir(tmp_path)

    fake_results = MagicMock()
    fake_results.results_dict = {"metrics/mAP50(B)": 0.42, "metrics/mAP50-95(B)": 0.21}
    fake_model = MagicMock()
    fake_model.train.return_value = fake_results

    with patch("train_yolo.YOLO", return_value=fake_model) as mock_yolo_cls, \
         patch("train_yolo.wandb") as mock_wandb, \
         patch("train_yolo.get_commit_hash", return_value="3f3e4b2"):
        result = run_training(str(config_file), version="vehicle_detector-yolov8s-20260722-143200")

    mock_yolo_cls.assert_called_once_with("yolov8s.pt")
    fake_model.train.assert_called_once_with(
        data="coco8.yaml", epochs=1, imgsz=640, batch=16, device="",
        project="runs/train", name="vehicle_detector-yolov8s-20260722-143200",
    )
    mock_wandb.init.assert_called_once()
    mock_wandb.finish.assert_called_once()

    assert result["model_version"] == "vehicle_detector-yolov8s-20260722-143200"
    assert Path(result["meta_path"]).exists()
    assert Path(result["meta_path"]).name == "model_meta.json"


def test_run_training_generates_version_when_not_given(tmp_path, monkeypatch):
    config_file = tmp_path / "yolo_vehicle.yaml"
    config_file.write_text(
        "model_name: vehicle_detector\n"
        "base_model: yolov8s.pt\n"
        "data: coco8.yaml\n"
        "epochs: 1\n"
        "imgsz: 640\n"
        "batch: 16\n"
        "project: smart-parking-ai\n"
    )
    monkeypatch.chdir(tmp_path)

    fake_results = MagicMock()
    fake_results.results_dict = {}
    fake_model = MagicMock()
    fake_model.train.return_value = fake_results

    with patch("train_yolo.YOLO", return_value=fake_model), \
         patch("train_yolo.wandb"), \
         patch("train_yolo.get_commit_hash", return_value="unknown"):
        result = run_training(str(config_file), base_model="yolov8m.pt")

    assert result["model_version"].startswith("vehicle_detector-yolov8m-")
```

- [ ] **Step 2: 테스트 실행 → 실패 확인**

Run: `pytest ai-training/tests/test_train_yolo_cli.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'train_yolo'`

- [ ] **Step 3: 최소 구현 작성**

`ai-training/scripts/train_yolo.py`:
```python
from __future__ import annotations
import argparse
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent.parent))

import wandb
from ultralytics import YOLO

from pipeline.config import load_config
from pipeline.versioning import generate_model_version, get_commit_hash
from pipeline.metadata import write_model_meta


def build_arg_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Train a YOLO detection model")
    parser.add_argument("--config", required=True)
    parser.add_argument("--base-model", default=None)
    parser.add_argument("--batch", type=int, default=None)
    parser.add_argument("--epochs", type=int, default=None)
    parser.add_argument("--version", default=None)
    return parser


def run_training(
    config_path: str,
    base_model: str | None = None,
    batch: int | None = None,
    epochs: int | None = None,
    version: str | None = None,
) -> dict:
    config = load_config(config_path, overrides={"base_model": base_model, "batch": batch, "epochs": epochs})
    model_version = version or generate_model_version(config["model_name"], config["base_model"])

    wandb.init(project=config["project"], name=model_version, config=config)

    model = YOLO(config["base_model"])
    results = model.train(
        data=config["data"],
        epochs=config["epochs"],
        imgsz=config["imgsz"],
        batch=config["batch"],
        device=config["device"],
        project="runs/train",
        name=model_version,
    )

    results_dict = getattr(results, "results_dict", {})
    metrics = {
        "mAP50": results_dict.get("metrics/mAP50(B)", 0.0),
        "mAP50-95": results_dict.get("metrics/mAP50-95(B)", 0.0),
    }

    weights_dir = Path("runs/train") / model_version / "weights"
    meta_path = write_model_meta(
        weights_dir=str(weights_dir),
        model_name=config["model_name"],
        model_version=model_version,
        base_model=config["base_model"],
        dataset=config["data"],
        hyperparams={"epochs": config["epochs"], "imgsz": config["imgsz"], "batch": config["batch"]},
        metrics=metrics,
        commit_hash=get_commit_hash(),
    )

    wandb.finish()

    return {
        "model_version": model_version,
        "best_weights": str(weights_dir / "best.pt"),
        "meta_path": meta_path,
    }


def main() -> None:
    args = build_arg_parser().parse_args()
    result = run_training(
        config_path=args.config,
        base_model=args.base_model,
        batch=args.batch,
        epochs=args.epochs,
        version=args.version,
    )
    print(result["model_version"])
    print(result["best_weights"])


if __name__ == "__main__":
    main()
```

`ai-training/configs/yolo_vehicle.yaml`:
```yaml
model_name: vehicle_detector
base_model: yolov8s.pt
data: coco8.yaml
epochs: 50
imgsz: 640
batch: 16
device: ""
project: smart-parking-ai
```

`ai-training/configs/yolo_plate.yaml`:
```yaml
model_name: plate_detector
base_model: yolov8s.pt
data: data/samples/plate/data.yaml
epochs: 50
imgsz: 640
batch: 16
device: ""
project: smart-parking-ai
```

- [ ] **Step 4: 테스트 실행 → 통과 확인**

Run: `pytest ai-training/tests/test_train_yolo_cli.py -v`
Expected: PASS (3 passed)

- [ ] **Step 5: 커밋**

```bash
git add ai-training/scripts/train_yolo.py ai-training/configs/yolo_vehicle.yaml ai-training/configs/yolo_plate.yaml ai-training/tests/test_train_yolo_cli.py
git commit -m "feat(ai): add train_yolo.py CLI orchestration"
```

---

### Task 6: 엔드투엔드 스모크 검증

**Files:**
- Create: `ai-training/data/README.md`
- (실행만, 코드 변경 없음) `ai-training/data/samples/plate/` — Task 4의 CLI로 생성

**Interfaces:**
- Consumes: `scripts/train_yolo.py` CLI (Task 5), `scripts/make_plate_smoke_dataset.py` CLI (Task 4), `configs/yolo_vehicle.yaml` / `configs/yolo_plate.yaml` (Task 5)

이 태스크는 유닛 테스트가 아니라 파이프라인 전체가 실제로 끝까지 도는지(설계 문서 §4 스모크테스트 목표) 수동으로 확인한다. `WANDB_MODE=offline`으로 실행해 W&B 계정 로그인 없이도 검증 가능하게 한다.

- [ ] **Step 1: 의존성 설치**

Run: `pip install -r ai-training/requirements.txt`
Expected: 설치 완료, 에러 없음

- [ ] **Step 2: 번호판 스모크 데이터 생성**

Run: `python ai-training/scripts/make_plate_smoke_dataset.py --output ai-training/data/samples/plate`
Expected: stdout에 `ai-training/data/samples/plate/data.yaml` 경로 출력, `ai-training/data/samples/plate/images/`에 8개 `.jpg`, `labels/`에 8개 `.txt` 생성

- [ ] **Step 3: `data/README.md` 작성**

`ai-training/data/README.md`:
```markdown
# 데이터 안내

## 차량 탐지 (`configs/yolo_vehicle.yaml`)

기본값은 Ultralytics 내장 `coco8.yaml`(이미지 8장)이며 최초 실행 시 자동 다운로드된다.
실데이터로 전환하려면 `configs/yolo_vehicle.yaml`의 `data:` 값을 Ultralytics 표준 형식
(`path`, `train`, `val`, `nc`, `names`)의 데이터셋 YAML 경로로 바꾼다.

## 번호판 검출 (`configs/yolo_plate.yaml`)

`scripts/make_plate_smoke_dataset.py`가 생성한 합성 데이터(`data/samples/plate/`)를
기본값으로 사용한다. 이 데이터는 학습 루프 동작 검증용이며 정확도는 무의미하다.
실데이터(AI Hub 변환본 또는 CVAT export)가 준비되면 `configs/yolo_plate.yaml`의
`data:` 값만 실데이터의 `data.yaml` 경로로 바꾼다.
```

- [ ] **Step 4: 차량 탐지 모델 스모크 학습**

Run: `cd ai-training && WANDB_MODE=offline python scripts/train_yolo.py --config configs/yolo_vehicle.yaml --epochs 1`
Expected: 에러 없이 종료, stdout 마지막 두 줄에 `model_version`과 `best.pt` 경로 출력, `ai-training/runs/train/vehicle_detector-yolov8s-*/weights/best.pt`와 `model_meta.json` 생성 확인

- [ ] **Step 5: 번호판 검출 모델 스모크 학습**

Run: `cd ai-training && WANDB_MODE=offline python scripts/train_yolo.py --config configs/yolo_plate.yaml --epochs 1`
Expected: 에러 없이 종료, `ai-training/runs/train/plate_detector-yolov8s-*/weights/best.pt`와 `model_meta.json` 생성 확인, `model_meta.json`의 `commit_hash` 필드가 `"unknown"`이 아닌 실제 커밋 해시(git 저장소에 커밋이 있는 경우)로 채워졌는지 확인

- [ ] **Step 6: 커밋**

```bash
git add ai-training/data/README.md
git commit -m "docs(ai): add training data swap-in guide"
```

---

## Self-Review 결과

- **스펙 커버리지**: 설계 문서 §1(디렉터리)→Task 1/4/5/6, §2(config 스키마+CLI 오버라이드)→Task 1/5, §3(train_yolo.py 6단계 흐름)→Task 2/3/5, §4(스모크테스트 전략)→Task 4/6. §5(범위 제외), §6(향후 결정 사항)은 코드 작업이 아니므로 태스크 없음(의도된 제외).
- **플레이스홀더 스캔**: TBD/TODO 없음, 모든 스텝에 실행 가능한 코드 포함.
- **타입 일관성**: `run_training` 반환 dict 키(`model_version`, `best_weights`, `meta_path`)가 Task 5 정의와 Task 6 검증에서 동일하게 사용됨. `write_model_meta`/`generate_model_version`/`get_commit_hash` 시그니처가 Task 2/3에서 정의된 그대로 Task 5에서 호출됨을 확인.
