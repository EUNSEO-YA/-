# Jetson 판정 축(B 체인) 구현 계획 — T-01 / T-06 / T-07

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `hw/jetson`에 테스트 인프라를 세우고, 구역 기하 계산·구역 레지스트리를 baseline에서 이관한 뒤, `ZoneVisitTracker` → `restricted_zone` → `IncidentReducer`로 이어지는 판정 축을 구현한다.

**Architecture:** 순수 함수와 순수 상태 머신만 만든다. 카메라·YOLO·네트워크에 의존하는 코드는 이 계획에 없다. 의존 방향은 `parking/geometry` ← `parking/zone_registry` ← `parking/zone_visit_tracker` 단방향이며, 규칙과 `IncidentReducer`는 상태를 공유하지 않는다.

**Tech Stack:** Python 3.10.12, pytest, dataclasses, `typing.Protocol`, pydantic-settings

## Jira 티켓 매핑

Task 6개가 티켓 5개에 대응한다. 이관과 신규 구현을 한 브랜치에 섞지 않고("하나의 브랜치에는 한 가지 작업만", `docs/Git & Jira.md`), A 체인에 막히는 Task 6을 따로 떼어 나머지가 대기하지 않게 했다.

| 티켓 | 브랜치 | Task | 기점 |
|---|---|---|---|
| 421 | `chore/ai/421-jetson-pytest-foundation` | 1 | `origin/develop` |
| 422 | `refactor/ai/422-zone-geometry-migration` | 2·3 | 421 |
| 423 | `feature/ai/423-zone-visit-tracker` | 4 | 422 |
| 424 | `feature/ai/424-incident-reducer` | 5 | 421 |
| 425 | `feature/ai/425-restricted-zone-rule` | 6 | 423 + 424, **A의 `RuleContext` 대기** |

424가 421에서 갈라지는 이유는 `IncidentReducer`가 `IncidentSignal`/`IncidentTransition`만 쓰고 그 둘은 412가 이미 커밋했기 때문이다 — 기하·레지스트리 이관(422)을 기다릴 이유가 없다.

## Global Constraints

- 기준 커밋: `origin/develop` `e303986`. 이 문서의 모든 줄 번호는 이 커밋 기준이다. 인용 전 `git show origin/develop:<path>`로 확인할 것
- Python 3.10.12 (`hw/jetson/README.md`). `match` 문은 3.10에서 쓸 수 있으나 이 계획에서는 쓰지 않는다
- 모든 좌표는 0~1 정규화 값. 픽셀 좌표를 이 계층에 들이지 않는다
- 모든 `datetime`은 timezone-aware. naive datetime을 받으면 오류로 처리한다
- 임포트는 `src.` 절대 경로 (`hw/raspberry-pi` 관례와 동일)
- **식별자는 결정론적으로 생성한다.** `uuid4()`·`time.time()`·`datetime.now()`를 쓰지 않는다. 스펙 §8 시나리오 6("탐지 순서를 바꿔도 결과 동일")과 리플레이 결정론 검증이 이에 걸려 있다
- 임계값 기본값을 코드에 하드코딩하지 않는다. `config/settings.py`를 경유한다 (스펙 §4.7)
- 상태는 `(physical_vehicle_id, zone_id)`별로 독립 관리한다. 한 차량은 여러 구역을 동시 방문할 수 있다
- 파일 하나가 300줄을 넘으면 책임이 섞였다는 신호로 보고 분리를 검토한다

## 담당 경계 — A 체인과 겹치지 않게

A(관통 축)가 T-02에서 `hw/jetson/src/tracking/models.py`와 `hw/jetson/src/parking/models.py`를 수정한다. **이 계획의 어떤 작업도 그 두 파일을 수정하지 않는다.** 겹칠 뻔한 지점 두 개를 아래처럼 피했다.

| 겹칠 뻔한 것 | 처리 |
|---|---|
| baseline `BoundingBox`에 있는 `area()`/`center()`/검증이 412의 `tracking/models.BoundingBox`에는 없다 | 메서드를 추가하지 않고 `parking/geometry.py`에 자유 함수 `bbox_area`/`bbox_center`로 둔다. 기하 계산은 `parking` 계층 책임이므로(`데이터흐름.md` §3) 계층상으로도 이쪽이 맞다. `BoundingBox.__post_init__` 검증 추가는 A의 T-02 항목으로 남긴다 |
| `ZoneType`·`ParkingZone`을 `parking/models.py`에 넣으면 A와 충돌 | `parking/zone_registry.py`에 함께 둔다. B가 단독 소유하는 파일이다 |

`config/settings.py`에는 필드를 **추가만** 한다(§Task 4). A도 같은 파일을 건드릴 수 있으니 먼저 끝낸 쪽이 알린다.

## 파일 구조

| 파일 | 책임 |
|---|---|
| `hw/jetson/pyproject.toml` | 신규. pytest 설정(`pythonpath`) |
| `hw/jetson/requirements-dev.txt` | 신규. 테스트 전용 의존성 |
| `hw/jetson/tests/test_import_paths.py` | 신규. `src.` 임포트가 실행 위치와 무관하게 해석되는지 고정 |
| `hw/jetson/src/parking/geometry.py` | 폴리곤·bbox 기하 계산. 구역 메타데이터를 모른다 |
| `hw/jetson/src/parking/zone_registry.py` | `ZoneType`, `ParkingZone`, `ZoneRegistry`. 파일 기반 로딩과 검증 |
| `hw/jetson/src/parking/zone_visit_tracker.py` | 기존 `Protocol` 유지 + `InMemoryZoneVisitTracker` 구현 추가 |
| `hw/jetson/src/parking/incident_reducer.py` | 기존 `Protocol` 유지 + `InMemoryIncidentReducer` 구현 추가 |
| `hw/jetson/src/parking/rules/restricted_zone.py` | 전용구역 무자격 진입 판정 (순수 함수) |
| `hw/jetson/src/config/settings.py` | 임계값 필드 추가 |
| `hw/jetson/tests/parking/test_geometry.py` | 기하 계산 테스트 (baseline에서 이관) |
| `hw/jetson/tests/parking/test_zone_registry.py` | 구역 파싱 테스트 (baseline에서 이관) |
| `hw/jetson/tests/parking/test_zone_visit_tracker.py` | 방문 상태 머신 테스트 (신규) |
| `hw/jetson/tests/parking/test_incident_reducer.py` | 사건 축약 테스트 (신규) |
| `hw/jetson/tests/parking/rules/test_restricted_zone.py` | 규칙 테스트 (신규) |

---

## Task 1: 테스트 인프라 (T-01)

`hw/raspberry-pi`의 관례를 그대로 베끼지 않는다. 거기엔 pytest 설정도 `conftest.py`도 `tests/__init__.py`도 없고, `from src...` 임포트가 되는 이유는 `hw/raspberry-pi/`에서 `python -m pytest`를 실행할 때 현재 디렉터리가 `sys.path`에 들어가기 때문뿐이다. 실행 위치가 바뀌면 조용히 깨진다. `pyproject.toml`에 `pythonpath`를 명시해 실행 위치 의존을 없앤다.

**Files:**
- Create: `hw/jetson/requirements-dev.txt`
- Create: `hw/jetson/pyproject.toml`
- Create: `hw/jetson/tests/test_import_paths.py`
- Modify: `hw/jetson/README.md`

**Interfaces:**
- Consumes: 없음
- Produces: `pytest` 실행 환경. 이후 모든 Task가 `python -m pytest`로 테스트를 돌린다. 테스트 파일은 `hw/jetson/tests/` 아래에 두고 `src.` 절대 임포트를 쓴다

- [ ] **Step 1: 테스트 의존성 파일 생성**

`hw/jetson/requirements.txt`에 넣지 않는다. 그 파일은 Jetson 장치에 설치되는 런타임 의존성이고, 테스트 도구를 장치에 올릴 이유가 없다.

`hw/jetson/requirements-dev.txt`:

```
-r requirements.txt

# pythonpath 옵션이 pytest 7.0에서 도입됐다 — pyproject.toml 설정이 이 하한에 의존한다.
pytest>=7.0
```

- [ ] **Step 2: pytest 설정 생성**

`hw/jetson/pyproject.toml`:

```toml
[tool.pytest.ini_options]
# hw/jetson을 sys.path에 넣어 `from src.parking...` 임포트가 실행 위치와 무관하게
# 해석되게 한다. 이 줄이 없으면 hw/jetson 밖에서 pytest를 부를 때 임포트가 깨진다.
pythonpath = ["."]
testpaths = ["tests"]
# rootdir을 명시적으로 고정한다 — 상위에 다른 설정 파일이 생겨도 흔들리지 않는다.
addopts = "-ra"
```

- [ ] **Step 3: 임포트 경로를 고정하는 실패 테스트 작성**

`hw/jetson/tests/test_import_paths.py`:

```python
"""`src.` 절대 임포트가 실행 위치와 무관하게 해석되는지 고정한다.

이 테스트가 깨지면 pyproject.toml의 pythonpath 설정이 사라졌거나 rootdir이
바뀐 것이다. hw/raspberry-pi처럼 현재 디렉터리 의존으로 돌아가면 다른
디렉터리에서 pytest를 부르는 순간 전체 테스트가 임포트 에러로 죽는다.
"""

from pathlib import Path


def test_src_package_is_importable() -> None:
    from src.parking.models import ZoneVisitState

    assert ZoneVisitState.OUTSIDE.value == "OUTSIDE"


def test_tracking_models_are_importable() -> None:
    from src.tracking.models import MotionSignal

    assert MotionSignal.STATIONARY.value == "STATIONARY"


def test_rootdir_is_jetson_project_root() -> None:
    """pythonpath가 가리키는 곳이 hw/jetson인지 확인한다."""
    import src

    src_dir = Path(src.__file__).resolve().parent
    assert src_dir.name == "src"
    assert (src_dir.parent / "pyproject.toml").is_file()
```

- [ ] **Step 4: 테스트가 실패하는 것을 확인**

`hw/jetson/`에서:

```bash
uv run --with-requirements requirements-dev.txt python -m pytest tests/test_import_paths.py -v
```

Expected: 3개 모두 FAIL — `ModuleNotFoundError: No module named 'src'`가 아니라, Step 2의 `pyproject.toml`을 아직 안 만들었다면 실패한다. Step 1~2를 이미 만들었다면 이 단계는 PASS가 정상이며, 그 경우 `pyproject.toml`의 `pythonpath` 줄을 잠시 주석 처리해 FAIL을 한 번 확인한 뒤 되돌린다. 설정이 실제로 일하고 있음을 눈으로 확인하는 것이 목적이다.

- [ ] **Step 5: 테스트 통과 확인**

```bash
uv run --with-requirements requirements-dev.txt python -m pytest tests/test_import_paths.py -v
```

Expected: 3 passed

- [ ] **Step 6: 실행 위치 독립성 확인**

레포 루트(`c:\kiddo\ssafy\pjt1`)에서:

```bash
uv run --with-requirements hw/jetson/requirements-dev.txt python -m pytest hw/jetson/tests -v
```

Expected: 3 passed. 여기서 실패하면 `pythonpath = ["."]`가 rootdir 기준으로 해석되지 않는다는 뜻이므로 `pythonpath = ["hw/jetson"]`이 아니라 `pyproject.toml`이 있는 디렉터리가 rootdir로 잡히는지 `pytest --co -q` 출력의 rootdir 줄로 확인한다.

- [ ] **Step 7: README에 테스트 실행법 추가**

`hw/jetson/README.md`의 "패키지 설치" 절 뒤에 추가한다. 기존 문서가 venv 기준으로 쓰여 있으므로 두 방법을 함께 적는다.

```markdown
## 테스트 실행

### 개발 의존성 설치

```bash
pip install -r requirements-dev.txt
```

### 실행

```bash
python -m pytest
```

`pyproject.toml`이 `pythonpath`를 잡아주므로 레포 루트에서 실행해도 된다.

```bash
python -m pytest hw/jetson/tests
```
```

- [ ] **Step 8: 커밋**

```bash
git add hw/jetson/requirements-dev.txt hw/jetson/pyproject.toml hw/jetson/tests/test_import_paths.py hw/jetson/README.md
git commit -m "test(hw): Jetson pytest 인프라 구성 및 임포트 경로 고정"
```

---

## Task 2: 기하 계산 이관 (T-06a)

baseline `ai/tracking/jetson_vehicle_tracking_baseline.py`의 `:154-282`를 옮긴다. 두 곳을 바꾼다.

첫째, `zone_coverage_ratio`가 `ParkingZone`이 아니라 `NormalizedPolygon`을 받는다. baseline은 `ParkingZone`을 받아서 `zone.polygon.points`를 꺼내 쓰는데, 그러면 기하 모듈이 구역 메타데이터를 알아야 하고 `zone_registry` → `geometry` 방향과 반대 의존이 생겨 순환한다. 폴리곤만 받으면 순환이 사라지고 함수 의미도 그대로다.

둘째, `_polygon_area`를 `polygon_area`로 공개한다. baseline 테스트가 비공개 함수를 직접 부르며 "화이트박스 테스트"라고 주석을 달아 뒀는데, 면적 계산은 그 자체로 검증할 가치가 있는 공개 동작이다.

**Files:**
- Create: `hw/jetson/src/parking/geometry.py`
- Create: `hw/jetson/tests/parking/test_geometry.py`

**Interfaces:**
- Consumes: `src.tracking.models.BoundingBox` (412가 이미 커밋한 것, 수정하지 않음)
- Produces:
  - `NormalizedPolygon(points: tuple[tuple[float, float], ...])` — frozen dataclass, `__post_init__`이 정점 3개 이상·유한·0~1 범위를 검증
  - `polygon_area(points: Sequence[tuple[float, float]]) -> float`
  - `clip_polygon_to_bbox(points: Sequence[tuple[float, float]], bbox: BoundingBox) -> list[tuple[float, float]]`
  - `bbox_area(bbox: BoundingBox) -> float`
  - `bbox_center(bbox: BoundingBox) -> tuple[float, float]`
  - `overlap_ratio(polygon: NormalizedPolygon, bbox: BoundingBox) -> float` — 차체 면적 기준
  - `coverage_ratio(polygon: NormalizedPolygon, bbox: BoundingBox) -> float` — 구역 면적 기준

- [ ] **Step 1: 실패 테스트 작성**

`hw/jetson/tests/parking/test_geometry.py`. baseline 테스트 `ai/training/tests/test_tracking_baseline.py:83-120`을 옮긴 것이며, 값은 그대로 유지한다.

```python
"""구역 폴리곤 기하 계산 테스트. baseline test_tracking_baseline.py:83-120 이관."""

import math

import pytest

from src.parking.geometry import (
    NormalizedPolygon,
    bbox_area,
    bbox_center,
    coverage_ratio,
    overlap_ratio,
    polygon_area,
)
from src.tracking.models import BoundingBox

FULL_FRAME = ((0.0, 0.0), (1.0, 0.0), (1.0, 1.0), (0.0, 1.0))
SMALL_SQUARE = ((0.0, 0.0), (0.2, 0.0), (0.2, 0.2), (0.0, 0.2))


def test_polygon_area_of_square() -> None:
    assert polygon_area(SMALL_SQUARE) == pytest.approx(0.04)


def test_polygon_area_is_orientation_independent() -> None:
    """shoelace + abs()이므로 정점 순서(CW/CCW)가 결과를 바꾸지 않는다."""
    reversed_square = tuple(reversed(SMALL_SQUARE))
    assert polygon_area(reversed_square) == pytest.approx(polygon_area(SMALL_SQUARE))


def test_polygon_area_of_degenerate_is_zero() -> None:
    assert polygon_area(((0.0, 0.0), (0.1, 0.1))) == 0.0


def test_bbox_area_and_center() -> None:
    bbox = BoundingBox(0.2, 0.2, 0.4, 0.6)
    assert bbox_area(bbox) == pytest.approx(0.08)
    assert bbox_center(bbox) == pytest.approx((0.3, 0.4))


def test_overlap_ratio_full_containment() -> None:
    polygon = NormalizedPolygon(FULL_FRAME)
    bbox = BoundingBox(0.2, 0.2, 0.4, 0.4)
    assert overlap_ratio(polygon, bbox) == pytest.approx(1.0)


def test_overlap_ratio_no_overlap() -> None:
    polygon = NormalizedPolygon(SMALL_SQUARE)
    bbox = BoundingBox(0.5, 0.5, 0.7, 0.7)
    assert overlap_ratio(polygon, bbox) == 0.0


def test_overlap_ratio_half_overlap() -> None:
    polygon = NormalizedPolygon(SMALL_SQUARE)
    bbox = BoundingBox(0.1, 0.0, 0.3, 0.2)
    assert overlap_ratio(polygon, bbox) == pytest.approx(0.5)


def test_coverage_ratio_full_containment_regardless_of_bbox_size() -> None:
    """작은 구역을 훨씬 큰 바운딩박스가 덮어도 구역 면적 기준이라 100%가 나온다.

    차체 기준(overlap_ratio)으로는 7.1%밖에 안 되는 상황이다 — 트럭이 오토바이
    스팟을 덮는 경우가 이에 해당한다.
    """
    moto_spot = NormalizedPolygon(((0.10, 0.10), (0.15, 0.10), (0.15, 0.20), (0.10, 0.20)))
    truck_bbox = BoundingBox(0.06, 0.05, 0.40, 0.25)
    assert coverage_ratio(moto_spot, truck_bbox) == pytest.approx(1.0)


def test_coverage_ratio_partial_overlap() -> None:
    spot = NormalizedPolygon(((0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)))
    intruding_bbox = BoundingBox(0.05, 0.0, 0.24, 0.3)
    assert coverage_ratio(spot, intruding_bbox) == pytest.approx(0.75)


def test_coverage_ratio_no_overlap() -> None:
    spot = NormalizedPolygon(((0.00, 0.0), (0.20, 0.0), (0.20, 0.3), (0.00, 0.3)))
    far_bbox = BoundingBox(0.50, 0.50, 0.70, 0.70)
    assert coverage_ratio(spot, far_bbox) == 0.0


def test_polygon_rejects_fewer_than_three_points() -> None:
    with pytest.raises(ValueError, match="정점이 3개 이상"):
        NormalizedPolygon(((0.0, 0.0), (0.1, 0.1)))


def test_polygon_rejects_out_of_range_coordinate() -> None:
    with pytest.raises(ValueError, match="0~1 범위"):
        NormalizedPolygon(((0.0, 0.0), (1.5, 0.0), (1.0, 1.0)))


def test_polygon_rejects_non_finite_coordinate() -> None:
    with pytest.raises(ValueError, match="유한한"):
        NormalizedPolygon(((0.0, 0.0), (math.nan, 0.0), (1.0, 1.0)))
```

- [ ] **Step 2: 테스트가 실패하는 것을 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_geometry.py -v
```

Expected: collection error — `ModuleNotFoundError: No module named 'src.parking.geometry'`

- [ ] **Step 3: 기하 모듈 구현**

`hw/jetson/src/parking/geometry.py`:

```python
"""구역 폴리곤과 차량 바운딩박스의 기하 계산.

구역의 종류·번호·허용시간 같은 메타데이터를 알지 않는다. 폴리곤과 박스만
받아 비율을 돌려주므로 `zone_registry`가 이 모듈에 의존하고 그 반대는 없다.

`ai/tracking/jetson_vehicle_tracking_baseline.py:154-282`에서 이관했다. 이관 중
`zone_coverage_ratio(zone, bbox)`를 `coverage_ratio(polygon, bbox)`로 좁혀
`ParkingZone` 의존을 끊었고, `_polygon_area`를 `polygon_area`로 공개했다.
"""

from __future__ import annotations

import math
from dataclasses import dataclass
from typing import Callable, Sequence

from src.tracking.models import BoundingBox


@dataclass(frozen=True)
class NormalizedPolygon:
    """0~1 정규화 좌표 정점으로 표현한 구역 경계 (3개 이상, 단순 다각형 가정)."""

    points: tuple[tuple[float, float], ...]

    def __post_init__(self) -> None:
        if len(self.points) < 3:
            raise ValueError("폴리곤은 정점이 3개 이상이어야 합니다.")
        for x, y in self.points:
            if not (isinstance(x, (int, float)) and isinstance(y, (int, float))):
                raise ValueError("폴리곤 좌표는 숫자여야 합니다.")
            if not (math.isfinite(x) and math.isfinite(y)):
                raise ValueError("폴리곤 좌표는 유한한 숫자여야 합니다.")
            if not (0.0 <= x <= 1.0 and 0.0 <= y <= 1.0):
                raise ValueError("폴리곤 좌표는 0~1 범위여야 합니다.")


def bbox_area(bbox: BoundingBox) -> float:
    """바운딩박스 면적(정규화 단위)을 반환한다."""

    return (bbox.x2 - bbox.x1) * (bbox.y2 - bbox.y1)


def bbox_center(bbox: BoundingBox) -> tuple[float, float]:
    """바운딩박스 중심 좌표를 반환한다."""

    return ((bbox.x1 + bbox.x2) / 2.0, (bbox.y1 + bbox.y2) / 2.0)


def _lerp_x(a: tuple[float, float], b: tuple[float, float], x: float) -> tuple[float, float]:
    t = (x - a[0]) / (b[0] - a[0])
    return (x, a[1] + t * (b[1] - a[1]))


def _lerp_y(a: tuple[float, float], b: tuple[float, float], y: float) -> tuple[float, float]:
    t = (y - a[1]) / (b[1] - a[1])
    return (a[0] + t * (b[0] - a[0]), y)


def _clip_half_plane(
    points: Sequence[tuple[float, float]],
    inside: Callable[[tuple[float, float]], bool],
    intersect: Callable[[tuple[float, float], tuple[float, float]], tuple[float, float]],
) -> list[tuple[float, float]]:
    """Sutherland-Hodgman 알고리즘으로 다각형을 반평면 하나로 자른다."""

    if not points:
        return []
    output: list[tuple[float, float]] = []
    prev = points[-1]
    prev_inside = inside(prev)
    for curr in points:
        curr_inside = inside(curr)
        if curr_inside:
            if not prev_inside:
                output.append(intersect(prev, curr))
            output.append(curr)
        elif prev_inside:
            output.append(intersect(prev, curr))
        prev, prev_inside = curr, curr_inside
    return output


def clip_polygon_to_bbox(
    points: Sequence[tuple[float, float]], bbox: BoundingBox
) -> list[tuple[float, float]]:
    """구역 폴리곤을 차량 바운딩박스(축 정렬 사각형) 범위로 잘라낸다."""

    clipped = list(points)
    clipped = _clip_half_plane(clipped, lambda p: p[0] >= bbox.x1, lambda a, b: _lerp_x(a, b, bbox.x1))
    clipped = _clip_half_plane(clipped, lambda p: p[0] <= bbox.x2, lambda a, b: _lerp_x(a, b, bbox.x2))
    clipped = _clip_half_plane(clipped, lambda p: p[1] >= bbox.y1, lambda a, b: _lerp_y(a, b, bbox.y1))
    clipped = _clip_half_plane(clipped, lambda p: p[1] <= bbox.y2, lambda a, b: _lerp_y(a, b, bbox.y2))
    return clipped


def polygon_area(points: Sequence[tuple[float, float]]) -> float:
    """신 발끈(shoelace) 공식으로 다각형 면적을 계산한다. 정점 순서와 무관하다."""

    if len(points) < 3:
        return 0.0
    total = 0.0
    n = len(points)
    for i in range(n):
        x1, y1 = points[i]
        x2, y2 = points[(i + 1) % n]
        total += x1 * y2 - x2 * y1
    return abs(total) / 2.0


def overlap_ratio(polygon: NormalizedPolygon, bbox: BoundingBox) -> float:
    """겹친 면적이 **차체 면적**의 몇 배인지 계산한다 (0.0~1.0)."""

    area = bbox_area(bbox)
    if area <= 0.0:
        return 0.0
    return polygon_area(clip_polygon_to_bbox(polygon.points, bbox)) / area


def coverage_ratio(polygon: NormalizedPolygon, bbox: BoundingBox) -> float:
    """겹친 면적이 **구역 면적**의 몇 배인지 계산한다 (0.0~1.0).

    분모가 구역 자신의 면적이라 차량 크기와 무관하게 "이 구역이 얼마나
    침범당했는지"를 일관되게 잴 수 있다. 침범 판정용 지표다.
    """

    area = polygon_area(polygon.points)
    if area <= 0.0:
        return 0.0
    return polygon_area(clip_polygon_to_bbox(polygon.points, bbox)) / area
```

- [ ] **Step 4: 테스트 통과 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_geometry.py -v
```

Expected: 13 passed

- [ ] **Step 5: 커밋**

```bash
git add hw/jetson/src/parking/geometry.py hw/jetson/tests/parking/test_geometry.py
git commit -m "feat(hw): 구역 폴리곤 기하 계산을 baseline에서 이관"
```

---

## Task 3: 구역 레지스트리 이관 (T-06b)

baseline `:112-137`(구역 타입 상수)과 `:284-415`(`ParkingZone`, `ZoneRegistry`)를 옮긴다. 서버 GET·캐시 경로는 T-14이므로 **파일 기반 로딩만** 만든다.

baseline `ParkingZone`의 docstring에는 `allowed_minutes`와 `min_dwell_seconds`의 상호작용을 설명하는 40여 줄이 붙어 있다. 새 구조에서는 `ParkingEpisodeTracker`와 `ZoneVisitTracker`가 분리돼 그 상호작용 자체가 없으므로 옮기지 않는다.

**Files:**
- Create: `hw/jetson/src/parking/zone_registry.py`
- Create: `hw/jetson/tests/parking/test_zone_registry.py`

**Interfaces:**
- Consumes: `src.parking.geometry.NormalizedPolygon` (Task 2), `src.parking.models.ZoneId`
- Produces:
  - `ZoneType` — `GENERAL`, `DISABLED`, `EV_FAST`, `EV_SLOW`, `AISLE`, `ENTRY_EXIT`
  - `EV_ZONE_TYPES`, `RESTRICTED_ZONE_TYPES`, `SPOT_ZONE_TYPES`, `IGNORED_ZONE_TYPES_FOR_PARKING` — `frozenset[ZoneType]`
  - `ParkingZone(zone_id: ZoneId, zone_number: str, zone_type: ZoneType, polygon: NormalizedPolygon, allowed_minutes: float | None)`
  - `ZoneRegistry(zones: Sequence[ParkingZone])`, `.from_file(path: Path) -> ZoneRegistry`, `.all() -> tuple[ParkingZone, ...]`, `.get(zone_id: ZoneId) -> ParkingZone`
  - `ZoneRegistryError(RuntimeError)`

- [ ] **Step 1: 실패 테스트 작성**

`hw/jetson/tests/parking/test_zone_registry.py`. baseline `test_tracking_baseline.py:2063-2200`을 옮긴 것이다.

```python
"""구역 정의 파일 파싱 테스트. baseline test_tracking_baseline.py:2063-2200 이관."""

import json
from pathlib import Path

import pytest

from src.parking.zone_registry import (
    EV_ZONE_TYPES,
    RESTRICTED_ZONE_TYPES,
    ParkingZone,
    ZoneRegistry,
    ZoneRegistryError,
    ZoneType,
)

SQUARE = [[0.10, 0.20], [0.28, 0.20], [0.28, 0.55], [0.10, 0.55]]


def write_zones(tmp_path: Path, zones: list[dict]) -> Path:
    path = tmp_path / "zones.json"
    path.write_text(json.dumps({"zones": zones}, ensure_ascii=False), encoding="utf-8")
    return path


def test_parses_wire_format_camel_case(tmp_path: Path) -> None:
    path = write_zones(tmp_path, [
        {"zoneId": 12, "zoneNumber": "GEN-01", "zoneType": "GENERAL", "polygon": SQUARE},
    ])
    registry = ZoneRegistry.from_file(path)
    zone = registry.get(12)
    assert zone.zone_id == 12
    assert zone.zone_number == "GEN-01"
    assert zone.zone_type is ZoneType.GENERAL
    assert zone.allowed_minutes is None


def test_rejects_legacy_snake_case(tmp_path: Path) -> None:
    """snake_case로 읽으면 zone_id를 못 찾아 구역이 조용히 사라진다."""
    path = write_zones(tmp_path, [
        {"zone_id": 12, "zone_number": "GEN-01", "zone_type": "GENERAL", "polygon": SQUARE},
    ])
    with pytest.raises(ZoneRegistryError):
        ZoneRegistry.from_file(path)


def test_accepts_all_zone_types(tmp_path: Path) -> None:
    zones = [
        {"zoneId": i, "zoneNumber": f"Z-{i}", "zoneType": zone_type.value, "polygon": SQUARE,
         "allowedMinutes": 60 if zone_type in EV_ZONE_TYPES else None}
        for i, zone_type in enumerate(ZoneType, start=1)
    ]
    registry = ZoneRegistry.from_file(write_zones(tmp_path, zones))
    assert len(registry.all()) == len(ZoneType)


def test_rejects_empty_zones(tmp_path: Path) -> None:
    with pytest.raises(ZoneRegistryError, match="비어 있습니다"):
        ZoneRegistry.from_file(write_zones(tmp_path, []))


def test_rejects_duplicate_zone_id(tmp_path: Path) -> None:
    """ZoneRegistry가 zone_id로 dict를 만들므로 중복을 막지 않으면 구역이 조용히 덮인다."""
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "GEN-01", "zoneType": "GENERAL", "polygon": SQUARE},
        {"zoneId": 1, "zoneNumber": "GEN-02", "zoneType": "GENERAL", "polygon": SQUARE},
    ])
    with pytest.raises(ZoneRegistryError, match="zoneId가 중복"):
        ZoneRegistry.from_file(path)


def test_rejects_duplicate_zone_number(tmp_path: Path) -> None:
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "GEN-01", "zoneType": "GENERAL", "polygon": SQUARE},
        {"zoneId": 2, "zoneNumber": "GEN-01", "zoneType": "GENERAL", "polygon": SQUARE},
    ])
    with pytest.raises(ZoneRegistryError, match="zoneNumber가 중복"):
        ZoneRegistry.from_file(path)


def test_parses_allowed_minutes(tmp_path: Path) -> None:
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "EV-01", "zoneType": "EV_FAST", "polygon": SQUARE,
         "allowedMinutes": 60},
    ])
    assert ZoneRegistry.from_file(path).get(1).allowed_minutes == 60.0


def test_rejects_bool_allowed_minutes(tmp_path: Path) -> None:
    """bool은 int의 하위 타입이라 float(True) -> 1.0으로 조용히 통과한다."""
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "EV-01", "zoneType": "EV_FAST", "polygon": SQUARE,
         "allowedMinutes": True},
    ])
    with pytest.raises(ZoneRegistryError, match="bool"):
        ZoneRegistry.from_file(path)


def test_rejects_non_positive_allowed_minutes(tmp_path: Path) -> None:
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "EV-01", "zoneType": "EV_FAST", "polygon": SQUARE,
         "allowedMinutes": 0},
    ])
    with pytest.raises(ZoneRegistryError, match="양수"):
        ZoneRegistry.from_file(path)


def test_rejects_non_finite_allowed_minutes(tmp_path: Path) -> None:
    """json.loads는 표준이 아닌 Infinity 리터럴을 float로 파싱한다.

    통과하면 초과 비교가 항상 False가 돼 EV_OVERSTAY가 영구히 발동하지 않는
    조용한 실패가 된다.
    """
    path = tmp_path / "zones.json"
    path.write_text(
        '{"zones": [{"zoneId": 1, "zoneNumber": "EV-01", "zoneType": "EV_FAST",'
        f' "polygon": {json.dumps(SQUARE)}, "allowedMinutes": Infinity}}]}}',
        encoding="utf-8",
    )
    with pytest.raises(ZoneRegistryError, match="유한한"):
        ZoneRegistry.from_file(path)


def test_rejects_invalid_polygon(tmp_path: Path) -> None:
    path = write_zones(tmp_path, [
        {"zoneId": 1, "zoneNumber": "GEN-01", "zoneType": "GENERAL",
         "polygon": [[0.1, 0.2], [0.3, 0.4]]},
    ])
    with pytest.raises(ZoneRegistryError):
        ZoneRegistry.from_file(path)


def test_rejects_missing_file(tmp_path: Path) -> None:
    with pytest.raises(ZoneRegistryError, match="읽을 수 없습니다"):
        ZoneRegistry.from_file(tmp_path / "does-not-exist.json")


def test_rejects_malformed_json(tmp_path: Path) -> None:
    path = tmp_path / "zones.json"
    path.write_text("{not json", encoding="utf-8")
    with pytest.raises(ZoneRegistryError, match="JSON 형식"):
        ZoneRegistry.from_file(path)


def test_restricted_zone_types_cover_disabled_and_ev() -> None:
    assert ZoneType.DISABLED in RESTRICTED_ZONE_TYPES
    assert EV_ZONE_TYPES <= RESTRICTED_ZONE_TYPES
    assert ZoneType.GENERAL not in RESTRICTED_ZONE_TYPES
```

- [ ] **Step 2: 테스트가 실패하는 것을 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_zone_registry.py -v
```

Expected: collection error — `No module named 'src.parking.zone_registry'`

- [ ] **Step 3: 레지스트리 구현**

`hw/jetson/src/parking/zone_registry.py`:

```python
"""구역 정의 로딩과 구역 종류 분류.

`ai/tracking/jetson_vehicle_tracking_baseline.py:112-137`(구역 타입 상수)과
`:284-415`(`ParkingZone`, `ZoneRegistry`)에서 이관했다. 서버 GET·캐시 경로는
T-14 범위이므로 이 모듈은 파일 기반 로딩만 한다.

와이어 포맷은 camelCase다(`zoneId`, `zoneNumber`, `zoneType`, `polygon`,
`allowedMinutes`). 백엔드 응답과 `zones_pilot.json`이 이미 이 이름을 쓰므로
snake_case로 읽으면 구역이 조용히 사라진다.
"""

from __future__ import annotations

import json
import math
from dataclasses import dataclass
from enum import Enum
from pathlib import Path
from typing import Any, Mapping, Sequence

from src.parking.geometry import NormalizedPolygon
from src.parking.models import ZoneId


class ZoneRegistryError(RuntimeError):
    """구역 정의를 읽거나 검증하는 데 실패했다. 기동을 거부해야 하는 오류다."""


class ZoneType(str, Enum):
    """주차구역 종류. 설치 시 관리자가 폴리곤과 함께 1회 등록한다."""

    GENERAL = "GENERAL"
    DISABLED = "DISABLED"
    EV_FAST = "EV_FAST"
    EV_SLOW = "EV_SLOW"
    AISLE = "AISLE"
    ENTRY_EXIT = "ENTRY_EXIT"


# "전기차 충전구역이란 무엇인가"의 단일 정의. 값이 늘거나 줄면 여기만 고친다.
EV_ZONE_TYPES = frozenset({ZoneType.EV_FAST, ZoneType.EV_SLOW})
# 전용구역 — 자격 없는 차량의 진입이 위반이 되는 구역.
RESTRICTED_ZONE_TYPES = frozenset({ZoneType.DISABLED}) | EV_ZONE_TYPES
# 차를 세우는 칸. 통행로·입출차 구역은 판정용 참조 도형이라 제외한다.
SPOT_ZONE_TYPES = frozenset({ZoneType.GENERAL, ZoneType.DISABLED}) | EV_ZONE_TYPES
# 입출차 감지용 참고 구역은 주차 위반 판정 대상에서 제외한다.
IGNORED_ZONE_TYPES_FOR_PARKING = frozenset({ZoneType.ENTRY_EXIT})


@dataclass(frozen=True)
class ParkingZone:
    """설치 시 1회 캘리브레이션으로 등록되는 주차구역 정의.

    `zone_id`는 백엔드가 발급하는 기계 식별자이고 `zone_number`는 사람이 읽는
    구역 번호다. 백엔드로 나가는 페이로드는 `zone_id`를, 로그·오버레이는
    `zone_number`를 쓴다.

    `allowed_minutes`는 전기차 충전구역(`EV_FAST`/`EV_SLOW`)의 장기 점유 판단
    기준(분)이다. 다른 구역 타입에는 의미가 없어 기본값이 `None`이며, 이는
    "허용 시간 미설정"으로 해석해 초과 판정을 하지 않는다.
    """

    zone_id: ZoneId
    zone_number: str
    zone_type: ZoneType
    polygon: NormalizedPolygon
    allowed_minutes: float | None = None


class ZoneRegistry:
    """구역 정의 목록을 보관한다. 스키마는 백엔드 구역 API와 동일하게 맞춘다."""

    def __init__(self, zones: Sequence[ParkingZone]) -> None:
        self._zones: dict[ZoneId, ParkingZone] = {zone.zone_id: zone for zone in zones}

    @classmethod
    def from_file(cls, path: Path) -> "ZoneRegistry":
        """구역 정의 JSON 파일을 읽어 레지스트리를 만든다."""

        try:
            payload = json.loads(path.read_text(encoding="utf-8"))
        except OSError as exc:
            raise ZoneRegistryError(f"구역 정의 파일을 읽을 수 없습니다({path}): {exc}") from exc
        except json.JSONDecodeError as exc:
            raise ZoneRegistryError(f"구역 정의 JSON 형식이 올바르지 않습니다({path}): {exc}") from exc

        zones = [cls._parse_zone(item) for item in payload.get("zones", [])]
        if not zones:
            raise ZoneRegistryError(f"구역 정의가 비어 있습니다: {path}")

        # __init__이 zone_id로 dict를 만들어 나중 항목이 앞 항목을 조용히 덮어쓴다.
        # 여기서 막지 않으면 판정의 유일한 입력에서 구역 하나가 에러 없이 사라진다.
        seen_ids: set[ZoneId] = set()
        seen_numbers: set[str] = set()
        for zone in zones:
            if zone.zone_id in seen_ids:
                raise ZoneRegistryError(f"구역 정의에 zoneId가 중복되었습니다: {zone.zone_id} ({path})")
            if zone.zone_number in seen_numbers:
                raise ZoneRegistryError(f"구역 정의에 zoneNumber가 중복되었습니다: {zone.zone_number} ({path})")
            seen_ids.add(zone.zone_id)
            seen_numbers.add(zone.zone_number)
        return cls(zones)

    @staticmethod
    def _parse_zone(item: Mapping[str, Any]) -> ParkingZone:
        try:
            zone_id = ZoneId(int(item["zoneId"]))
            zone_number = str(item["zoneNumber"])
            zone_type = ZoneType(item["zoneType"])
            points = tuple((float(x), float(y)) for x, y in item["polygon"])
            raw_minutes = item.get("allowedMinutes")
            if isinstance(raw_minutes, bool):
                # bool은 int의 하위 타입이라 float(True) -> 1.0으로 조용히 통과한다.
                raise ZoneRegistryError(f"allowedMinutes에 bool을 쓸 수 없습니다: {item!r}")
            allowed_minutes = None if raw_minutes is None else float(raw_minutes)
            polygon = NormalizedPolygon(points)
        except ZoneRegistryError:
            raise
        except (KeyError, ValueError, TypeError) as exc:
            raise ZoneRegistryError(f"구역 정의 항목이 올바르지 않습니다: {item!r} ({exc})") from exc

        # json.loads는 표준이 아닌 NaN/Infinity 리터럴을 float로 그대로 파싱한다.
        # `nan <= 0`은 항상 False라서 양수 검사만으로는 NaN이 통과한다. 통과하면
        # 초과 비교가 항상 False가 돼 위반이 영구히 발동하지 않는 조용한 실패가 된다.
        if allowed_minutes is not None and not (math.isfinite(allowed_minutes) and allowed_minutes > 0):
            raise ZoneRegistryError(f"allowedMinutes는 유한한 양수여야 합니다: {item!r}")

        return ParkingZone(
            zone_id=zone_id,
            zone_number=zone_number,
            zone_type=zone_type,
            polygon=polygon,
            allowed_minutes=allowed_minutes,
        )

    def all(self) -> tuple[ParkingZone, ...]:
        """등록된 모든 구역을 반환한다."""

        return tuple(self._zones.values())

    def get(self, zone_id: ZoneId) -> ParkingZone:
        """구역 ID로 구역 정의를 조회한다."""

        try:
            return self._zones[zone_id]
        except KeyError as exc:
            raise ZoneRegistryError(f"등록되지 않은 zoneId입니다: {zone_id}") from exc
```

`NormalizedPolygon(points)`를 `try` 안에 넣은 이유는 폴리곤 검증 실패(`ValueError`)도 `ZoneRegistryError`로 감싸야 하기 때문이다. `ZoneRegistryError`를 먼저 재발생시키는 `except`가 없으면 bool 검사의 오류가 아래 `except (KeyError, ValueError, TypeError)`에 잡혀 메시지가 뭉개진다.

- [ ] **Step 4: 테스트 통과 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_zone_registry.py -v
```

Expected: 14 passed

- [ ] **Step 5: 커밋**

```bash
git add hw/jetson/src/parking/zone_registry.py hw/jetson/tests/parking/test_zone_registry.py
git commit -m "feat(hw): 구역 레지스트리와 구역 종류 분류를 baseline에서 이관"
```

---

## Task 4: 방문 상태 머신 (T-06c)

412가 `parking/zone_visit_tracker.py`에 남긴 `Protocol`과 정책 docstring을 구현한다. 파일의 기존 내용은 지우지 않고 구현 클래스를 아래에 추가한다.

계약 docstring이 정하지 않은 것 두 개를 여기서 정한다.

**`entered_at`은 확인 시각이 아니라 후보 시각으로 잡는다.** EV 장기 점유가 `ZoneVisit` 점유 시간으로 판단되므로(스펙 §2), 확인시간만큼 늦게 잡으면 점유 시간이 그만큼 짧게 측정된다. 차량이 실제로 들어온 시점이 `entered_candidate_at`이다.

**방문이 닫히는 프레임에서는 닫힌 방문을 한 번 반환한다.** docstring은 "활성 방문이 없으면 `None`"이라고만 적었는데, 규칙이 `matched=false`를 만들어 `RESOLVE`를 일으키려면 종료를 알아야 한다. 그래서 `EXITING → OUTSIDE`로 넘어가는 프레임에서 `exited_at`이 채워진 방문을 반환하고, 그 다음 프레임부터 `None`을 반환한다.

**`visit_id`는 결정론적으로 만든다.** `f"{physical_vehicle_id}:{zone_id}:{entered_candidate_at.isoformat()}"`. `uuid4()`를 쓰면 같은 입력으로 두 번 돌린 결과가 달라져 리플레이 결정론 검증이 불가능해진다.

**확인시간은 벽시계 차이가 아니라 관측된 시간의 누적으로 잰다.** 이게 이 Task에서 가장 틀리기 쉬운 지점이다. `observed_at - entered_candidate_at`으로 계산하면 그 사이에 낀 `UNKNOWN` 구간이 확인시간에 그대로 포함돼, "관측이 끊긴 시간은 누적하지 않는다"는 계약과 정반대가 된다. 카메라가 10초 먹통이었다는 사실이 진입 확인을 앞당기는 셈이다.

구현 방식은 이렇다. 슬롯에 `accumulated_seconds`와 `last_observed_at`을 둔다. 같은 신호가 연속으로 올 때만 두 관측 사이 간격을 `accumulated_seconds`에 더하고, `UNKNOWN`을 만나면 `last_observed_at`을 `None`으로 만들어 **누적 사슬을 끊는다**. 이미 쌓인 값은 그대로 보존한다 — 계약이 "누적하지도, 초기화하지도 않는다"고 한 것이 정확히 이 동작이다. 사슬이 끊긴 뒤 첫 관측은 간격 0을 기여하고 사슬을 다시 시작한다.

**Files:**
- Modify: `hw/jetson/src/parking/zone_visit_tracker.py`
- Modify: `hw/jetson/src/config/settings.py`
- Modify: `hw/jetson/.env.example`
- Create: `hw/jetson/tests/conftest.py`
- Create: `hw/jetson/tests/parking/test_zone_visit_tracker.py`

**Interfaces:**
- Consumes: `src.parking.models.{PresenceSignal, ZoneId, ZoneVisit, ZoneVisitId, ZoneVisitState}`, `src.tracking.models.PhysicalVehicleId`
- Produces:
  - `InMemoryZoneVisitTracker(*, entry_confirm_seconds: float, exit_confirm_seconds: float)`
  - `.update(*, physical_vehicle_id, zone_id, signal, observed_at) -> ZoneVisit | None`
  - `.active_visits(physical_vehicle_id) -> tuple[ZoneVisit, ...]` — 규칙이 `INSIDE` 방문만 뽑아 쓰기 위한 조회
  - `Settings.zone_entry_confirm_seconds: float`, `Settings.zone_exit_confirm_seconds: float` (기본값 없음 — 필수 설정)

- [ ] **Step 1: 설정 필드 추가**

`hw/jetson/src/config/settings.py`의 `Settings` 클래스에 두 필드만 추가한다. **기본값을 주지 않는다** — 스펙 §4.7이 정한 대로, 측정되지 않은 값이 기본값으로 굳어 조용히 배포되는 것을 막는다.

겹침 비율 임계값(`PRESENT`/`ABSENT`를 가르는 값)은 여기서 추가하지 않는다. 그 값을 읽는 코드는 `parking/pipeline`이고 T-08 범위다. 지금 넣으면 아무도 읽지 않는 필수 설정이 생겨 `.env` 없이는 앱이 기동하지 않는다.

```python
class Settings(BaseSettings):
    app_name: str = "Smart Parking Jetson API"
    app_host: str = "0.0.0.0"
    app_port: int = 8000
    log_level: str = "INFO"

    backend_base_url: str = "http://localhost:8080"

    hw_api_key: str = ""
    internal_api_key: str = ""

    # 구역 방문 확인시간(초). 기본값을 두지 않는 이유는 스펙 §4.7에 있다 —
    # zone_entry_confirm_seconds가 전용구역 진입 즉시 판정의 유일한 오탐
    # 방어선이고, 실측값은 T-18이 파일럿 영상 리플레이로 산출한다.
    zone_entry_confirm_seconds: float
    zone_exit_confirm_seconds: float
```

`hw/jetson/.env.example`에 추가한다. 실측값이 아님을 주석으로 명시한다.

```
# 구역 방문 확인시간(초) — T-18에서 파일럿 영상으로 산출할 값이다.
# 아래는 개발 편의용 임시값이며 운영 기본값이 아니다.
ZONE_ENTRY_CONFIRM_SECONDS=3.0
ZONE_EXIT_CONFIRM_SECONDS=3.0
```

- [ ] **Step 2: 테스트용 설정 픽스처 추가**

기본값 없는 필드를 추가했으므로 `.env` 없이 `get_settings()`를 부르면 `ValidationError`가 난다. `src/main.py`가 모듈 수준에서 `get_settings()`를 호출하므로, `src.main`을 임포트하는 테스트가 생기는 순간 전체가 깨진다. 미리 막는다.

`hw/jetson/tests/conftest.py`:

```python
"""테스트 전역 설정.

Settings에 기본값 없는 필수 필드가 있어 .env 없이 get_settings()를 부르면
ValidationError가 난다. 순수 로직 테스트가 환경 파일 존재에 의존하지 않도록
여기서 값을 주입한다. 실제 임계값은 .env로 주며 이 값은 테스트용이다.
"""

import pytest

REQUIRED_ENV = {
    "ZONE_ENTRY_CONFIRM_SECONDS": "3.0",
    "ZONE_EXIT_CONFIRM_SECONDS": "3.0",
}


@pytest.fixture(autouse=True)
def _required_settings_env(monkeypatch: pytest.MonkeyPatch) -> None:
    for key, value in REQUIRED_ENV.items():
        monkeypatch.setenv(key, value)
    # get_settings가 lru_cache라 앞선 테스트의 캐시가 남으면 주입이 무시된다.
    from src.config.settings import get_settings

    get_settings.cache_clear()
```

- [ ] **Step 3: 실패 테스트 작성**

`hw/jetson/tests/parking/test_zone_visit_tracker.py`:

```python
"""구역 방문 상태 머신 테스트. 카메라·모델 없이 도는 순수 상태 머신이다."""

from datetime import datetime, timedelta, timezone

import pytest

from src.parking.models import PresenceSignal, ZoneId, ZoneVisitState
from src.parking.zone_visit_tracker import InMemoryZoneVisitTracker
from src.tracking.models import PhysicalVehicleId

T0 = datetime(2026, 7, 31, 10, 0, 0, tzinfo=timezone.utc)
CAR = PhysicalVehicleId("pv-1")
OTHER_CAR = PhysicalVehicleId("pv-2")
ZONE = ZoneId(12)
OTHER_ZONE = ZoneId(13)


def make_tracker(entry: float = 3.0, exit_: float = 3.0) -> InMemoryZoneVisitTracker:
    return InMemoryZoneVisitTracker(entry_confirm_seconds=entry, exit_confirm_seconds=exit_)


def at(seconds: float) -> datetime:
    return T0 + timedelta(seconds=seconds)


def feed(tracker, signal, seconds, *, vehicle=CAR, zone=ZONE):
    return tracker.update(
        physical_vehicle_id=vehicle, zone_id=zone, signal=signal, observed_at=at(seconds)
    )


def test_absent_from_outside_returns_none() -> None:
    tracker = make_tracker()
    assert feed(tracker, PresenceSignal.ABSENT, 0) is None


def test_first_present_enters_entering_state() -> None:
    tracker = make_tracker()
    visit = feed(tracker, PresenceSignal.PRESENT, 0)
    assert visit is not None
    assert visit.state is ZoneVisitState.ENTERING
    assert visit.entered_candidate_at == T0
    assert visit.entered_at is None


def test_present_for_confirm_seconds_becomes_inside() -> None:
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    assert feed(tracker, PresenceSignal.PRESENT, 2.9).state is ZoneVisitState.ENTERING
    visit = feed(tracker, PresenceSignal.PRESENT, 3.0)
    assert visit.state is ZoneVisitState.INSIDE


def test_entered_at_is_candidate_time_not_confirm_time() -> None:
    """점유 시간을 재는 기준이므로 실제 진입 시점으로 잡아야 한다.

    확인 시각으로 잡으면 EV 장기 점유가 확인시간만큼 짧게 측정된다.
    """
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    visit = feed(tracker, PresenceSignal.PRESENT, 3.0)
    assert visit.entered_at == T0


def test_absent_during_entering_discards_candidate() -> None:
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    assert feed(tracker, PresenceSignal.ABSENT, 1.0) is None
    # 다시 PRESENT면 후보 시각이 새로 잡힌다.
    visit = feed(tracker, PresenceSignal.PRESENT, 2.0)
    assert visit.entered_candidate_at == at(2.0)


def test_absent_during_inside_enters_exiting() -> None:
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    visit = feed(tracker, PresenceSignal.ABSENT, 2.0)
    assert visit.state is ZoneVisitState.EXITING
    assert visit.exit_candidate_at == at(2.0)
    assert visit.exited_at is None


def test_present_during_exiting_returns_to_inside() -> None:
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    feed(tracker, PresenceSignal.ABSENT, 2.0)
    visit = feed(tracker, PresenceSignal.PRESENT, 3.0)
    assert visit.state is ZoneVisitState.INSIDE
    assert visit.exit_candidate_at is None
    assert visit.entered_at == T0


def test_absent_for_exit_confirm_seconds_closes_visit() -> None:
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    feed(tracker, PresenceSignal.ABSENT, 2.0)
    closed = feed(tracker, PresenceSignal.ABSENT, 5.0)
    assert closed.state is ZoneVisitState.OUTSIDE
    assert closed.exited_at == at(2.0)


def test_closed_visit_is_returned_exactly_once() -> None:
    """규칙이 RESOLVE를 만들려면 종료를 한 번은 봐야 하고, 두 번 보면 중복이 된다."""
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    feed(tracker, PresenceSignal.ABSENT, 2.0)
    assert feed(tracker, PresenceSignal.ABSENT, 5.0) is not None
    assert feed(tracker, PresenceSignal.ABSENT, 6.0) is None


def test_unknown_does_not_advance_entry_timer() -> None:
    """UNKNOWN 구간은 확인시간에 누적되지 않는다.

    벽시계 차이로 확인시간을 재면 이 테스트가 깨진다 — 카메라가 10초 먹통이었다는
    사실이 진입 확인을 앞당기면 안 된다.
    """
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    visit = feed(tracker, PresenceSignal.UNKNOWN, 10.0)
    assert visit.state is ZoneVisitState.ENTERING
    # 공백 뒤 첫 관측은 누적 사슬을 다시 시작하므로 간격 0을 기여한다.
    assert feed(tracker, PresenceSignal.PRESENT, 10.5).state is ZoneVisitState.ENTERING
    # 여기서부터 다시 3초를 관측해야 확인된다.
    assert feed(tracker, PresenceSignal.PRESENT, 13.5).state is ZoneVisitState.INSIDE


def test_unknown_preserves_already_accumulated_time() -> None:
    """공백이 기존 누적을 초기화하지도 않는다 — 계약은 '누적도 초기화도 안 함'이다."""
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 2.0)  # 누적 2.0
    feed(tracker, PresenceSignal.UNKNOWN, 50.0)  # 사슬만 끊김, 누적 2.0 보존
    feed(tracker, PresenceSignal.PRESENT, 51.0)  # 간격 0 기여, 누적 2.0
    assert feed(tracker, PresenceSignal.PRESENT, 52.0).state is ZoneVisitState.INSIDE  # 누적 3.0


def test_unknown_does_not_advance_exit_timer() -> None:
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    feed(tracker, PresenceSignal.ABSENT, 2.0)
    feed(tracker, PresenceSignal.UNKNOWN, 20.0)
    assert feed(tracker, PresenceSignal.ABSENT, 20.5).state is ZoneVisitState.EXITING
    assert feed(tracker, PresenceSignal.ABSENT, 23.5).state is ZoneVisitState.OUTSIDE


def test_unknown_does_not_reset_inside_state() -> None:
    tracker = make_tracker(entry=1.0, exit_=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    feed(tracker, PresenceSignal.PRESENT, 1.0)
    visit = feed(tracker, PresenceSignal.UNKNOWN, 100.0)
    assert visit.state is ZoneVisitState.INSIDE
    assert visit.entered_at == T0


def test_unknown_from_outside_returns_none() -> None:
    tracker = make_tracker()
    assert feed(tracker, PresenceSignal.UNKNOWN, 0) is None


def test_one_vehicle_can_visit_two_zones_at_once() -> None:
    tracker = make_tracker(entry=1.0)
    feed(tracker, PresenceSignal.PRESENT, 0, zone=ZONE)
    feed(tracker, PresenceSignal.PRESENT, 0, zone=OTHER_ZONE)
    a = feed(tracker, PresenceSignal.PRESENT, 1.0, zone=ZONE)
    b = feed(tracker, PresenceSignal.PRESENT, 1.0, zone=OTHER_ZONE)
    assert a.state is ZoneVisitState.INSIDE
    assert b.state is ZoneVisitState.INSIDE
    assert a.visit_id != b.visit_id


def test_two_vehicles_in_same_zone_are_independent() -> None:
    tracker = make_tracker(entry=3.0)
    feed(tracker, PresenceSignal.PRESENT, 0, vehicle=CAR)
    feed(tracker, PresenceSignal.PRESENT, 2.0, vehicle=OTHER_CAR)
    assert feed(tracker, PresenceSignal.PRESENT, 3.0, vehicle=CAR).state is ZoneVisitState.INSIDE
    assert feed(tracker, PresenceSignal.PRESENT, 3.0, vehicle=OTHER_CAR).state is ZoneVisitState.ENTERING


def test_revisit_after_close_gets_new_visit_id() -> None:
    tracker = make_tracker(entry=1.0, exit_=1.0)
    feed(tracker, PresenceSignal.PRESENT, 0)
    first = feed(tracker, PresenceSignal.PRESENT, 1.0)
    feed(tracker, PresenceSignal.ABSENT, 2.0)
    feed(tracker, PresenceSignal.ABSENT, 4.0)
    feed(tracker, PresenceSignal.PRESENT, 10.0)
    second = feed(tracker, PresenceSignal.PRESENT, 11.0)
    assert second.visit_id != first.visit_id


def test_visit_id_is_deterministic() -> None:
    """같은 입력을 두 번 돌리면 같은 visit_id가 나와야 리플레이 검증이 가능하다."""
    ids = []
    for _ in range(2):
        tracker = make_tracker(entry=1.0)
        feed(tracker, PresenceSignal.PRESENT, 0)
        ids.append(feed(tracker, PresenceSignal.PRESENT, 1.0).visit_id)
    assert ids[0] == ids[1]


def test_active_visits_returns_only_inside_visits() -> None:
    tracker = make_tracker(entry=1.0)
    feed(tracker, PresenceSignal.PRESENT, 0, zone=ZONE)
    feed(tracker, PresenceSignal.PRESENT, 1.0, zone=ZONE)
    feed(tracker, PresenceSignal.PRESENT, 1.0, zone=OTHER_ZONE)  # ENTERING
    active = tracker.active_visits(CAR)
    assert [visit.zone_id for visit in active] == [ZONE]


def test_naive_datetime_is_rejected() -> None:
    tracker = make_tracker()
    with pytest.raises(ValueError, match="timezone"):
        tracker.update(
            physical_vehicle_id=CAR,
            zone_id=ZONE,
            signal=PresenceSignal.PRESENT,
            observed_at=datetime(2026, 7, 31, 10, 0, 0),
        )
```

- [ ] **Step 4: 테스트가 실패하는 것을 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_zone_visit_tracker.py -v
```

Expected: collection error — `ImportError: cannot import name 'InMemoryZoneVisitTracker'`

- [ ] **Step 5: 상태 머신 구현**

`hw/jetson/src/parking/zone_visit_tracker.py`의 기존 `Protocol` 정의 아래에 추가한다. 기존 임포트에 `dataclass`, `replace`, `ZoneVisitId`, `ZoneVisitState`를 더한다.

```python
from dataclasses import dataclass, replace

from src.parking.models import (
    PresenceSignal,
    ZoneId,
    ZoneVisit,
    ZoneVisitId,
    ZoneVisitState,
)


@dataclass
class _VisitSlot:
    """(차량, 구역) 한 쌍의 가변 상태. 외부에는 frozen ZoneVisit만 내보낸다.

    `accumulated_seconds`는 현재 전이(진입 확인 또는 이탈 확인)를 향해 **관측된**
    시간의 합이다. 벽시계 경과가 아니다. `last_observed_at`이 `None`이면 직전에
    UNKNOWN을 만나 누적 사슬이 끊긴 상태이며, 다음 관측은 간격 0을 기여한다.
    """

    visit: ZoneVisit
    accumulated_seconds: float = 0.0
    last_observed_at: datetime | None = None
    closed_reported: bool = False

    def accumulate(self, observed_at: datetime) -> float:
        """직전 관측과의 간격을 누적하고 누적값을 반환한다.

        사슬이 끊겼으면(UNKNOWN 직후) 간격을 더하지 않고 사슬만 다시 잇는다.
        """

        if self.last_observed_at is not None:
            self.accumulated_seconds += (observed_at - self.last_observed_at).total_seconds()
        self.last_observed_at = observed_at
        return self.accumulated_seconds

    def restart(self, observed_at: datetime | None) -> None:
        """누적을 0으로 되돌린다. 상태 전이가 일어난 직후에 부른다."""

        self.accumulated_seconds = 0.0
        self.last_observed_at = observed_at

    def break_chain(self) -> None:
        """누적 사슬만 끊는다. 이미 쌓인 값은 보존한다 (UNKNOWN 처리)."""

        self.last_observed_at = None


class InMemoryZoneVisitTracker:
    """구역 존재 신호를 연속적인 ZoneVisit 상태로 변환한다.

    상태는 (physical_vehicle_id, zone_id)별로 독립이다. 한 차량이 여러 구역에
    동시에 INSIDE일 수 있고, 한 구역에 여러 차량이 동시에 INSIDE일 수 있다.

    UNKNOWN은 시간을 누적하지도, 기존 상태를 초기화하지도 않는다 — 관측이
    끊긴 구간을 진입·이탈 확인시간에 넣으면 카메라 장애가 판정을 바꾼다.
    """

    def __init__(self, *, entry_confirm_seconds: float, exit_confirm_seconds: float) -> None:
        if entry_confirm_seconds < 0 or exit_confirm_seconds < 0:
            raise ValueError("확인시간은 음수일 수 없습니다.")
        self._entry_confirm_seconds = entry_confirm_seconds
        self._exit_confirm_seconds = exit_confirm_seconds
        self._slots: dict[tuple[PhysicalVehicleId, ZoneId], _VisitSlot] = {}

    def update(
        self,
        *,
        physical_vehicle_id: PhysicalVehicleId,
        zone_id: ZoneId,
        signal: PresenceSignal,
        observed_at: datetime,
    ) -> ZoneVisit | None:
        """현재 방문을 반환한다. 활성 방문이 없으면 None을 반환한다.

        방문이 닫히는 프레임에서는 `exited_at`이 채워진 방문을 한 번 반환한다 —
        규칙이 `matched=false`를 만들어 RESOLVE를 일으키려면 종료를 봐야 한다.
        그 다음 프레임부터는 None이다.
        """

        if observed_at.tzinfo is None:
            raise ValueError("observed_at은 timezone-aware datetime이어야 합니다.")

        key = (physical_vehicle_id, zone_id)
        slot = self._slots.get(key)

        if signal is PresenceSignal.UNKNOWN:
            # 시간을 누적하지 않고 상태도 바꾸지 않는다. 이미 쌓인 누적은
            # 보존하고 사슬만 끊는다.
            if slot is None or slot.closed_reported:
                return None
            slot.break_chain()
            return slot.visit

        if slot is None:
            if signal is PresenceSignal.ABSENT:
                return None
            return self._open_candidate(key, physical_vehicle_id, zone_id, observed_at)

        if slot.closed_reported:
            # 종료를 이미 알린 슬롯이다. PRESENT면 새 방문을 시작한다.
            if signal is PresenceSignal.ABSENT:
                return None
            return self._open_candidate(key, physical_vehicle_id, zone_id, observed_at)

        visit = slot.visit
        if visit.state is ZoneVisitState.ENTERING:
            return self._advance_entering(slot, signal, observed_at)
        if visit.state is ZoneVisitState.INSIDE:
            return self._advance_inside(slot, signal, observed_at)
        if visit.state is ZoneVisitState.EXITING:
            return self._advance_exiting(slot, signal, observed_at)
        return visit

    def active_visits(self, physical_vehicle_id: PhysicalVehicleId) -> tuple[ZoneVisit, ...]:
        """이 차량의 INSIDE 방문만 반환한다. 규칙 평가의 입력이다."""

        return tuple(
            slot.visit
            for (vehicle_id, _zone_id), slot in self._slots.items()
            if vehicle_id == physical_vehicle_id
            and not slot.closed_reported
            and slot.visit.state is ZoneVisitState.INSIDE
        )

    def _open_candidate(
        self,
        key: tuple[PhysicalVehicleId, ZoneId],
        physical_vehicle_id: PhysicalVehicleId,
        zone_id: ZoneId,
        observed_at: datetime,
    ) -> ZoneVisit:
        visit = ZoneVisit(
            visit_id=self._make_visit_id(physical_vehicle_id, zone_id, observed_at),
            physical_vehicle_id=physical_vehicle_id,
            zone_id=zone_id,
            state=ZoneVisitState.ENTERING,
            entered_candidate_at=observed_at,
        )
        slot = _VisitSlot(visit=visit, last_observed_at=observed_at)
        self._slots[key] = slot
        # 확인시간이 0이면 첫 관측으로 즉시 확정한다.
        if self._entry_confirm_seconds <= 0.0:
            slot.visit = replace(visit, state=ZoneVisitState.INSIDE, entered_at=observed_at)
            slot.restart(observed_at)
        return slot.visit

    def _advance_entering(
        self, slot: _VisitSlot, signal: PresenceSignal, observed_at: datetime
    ) -> ZoneVisit | None:
        if signal is PresenceSignal.ABSENT:
            # 진입 확인 전에 사라졌다. 후보를 버린다 — 방문이 성립하지 않았으므로
            # 닫힌 방문으로 보고하지 않는다.
            del self._slots[(slot.visit.physical_vehicle_id, slot.visit.zone_id)]
            return None

        if slot.accumulate(observed_at) >= self._entry_confirm_seconds:
            slot.visit = replace(
                slot.visit,
                state=ZoneVisitState.INSIDE,
                # 점유 시간의 기준이므로 확인 시각이 아니라 실제 진입 시점을 쓴다.
                entered_at=slot.visit.entered_candidate_at,
            )
            slot.restart(observed_at)
        return slot.visit

    def _advance_inside(
        self, slot: _VisitSlot, signal: PresenceSignal, observed_at: datetime
    ) -> ZoneVisit:
        if signal is PresenceSignal.PRESENT:
            # INSIDE에서는 누적할 전이가 없다. 사슬만 이어 둔다.
            slot.last_observed_at = observed_at
            return slot.visit

        slot.visit = replace(
            slot.visit, state=ZoneVisitState.EXITING, exit_candidate_at=observed_at
        )
        slot.restart(observed_at)
        if self._exit_confirm_seconds <= 0.0:
            slot.visit = replace(
                slot.visit, state=ZoneVisitState.OUTSIDE, exited_at=observed_at
            )
            slot.closed_reported = True
        return slot.visit

    def _advance_exiting(
        self, slot: _VisitSlot, signal: PresenceSignal, observed_at: datetime
    ) -> ZoneVisit:
        if signal is PresenceSignal.PRESENT:
            slot.visit = replace(
                slot.visit, state=ZoneVisitState.INSIDE, exit_candidate_at=None
            )
            slot.restart(observed_at)
            return slot.visit

        if slot.accumulate(observed_at) >= self._exit_confirm_seconds:
            slot.visit = replace(
                slot.visit,
                state=ZoneVisitState.OUTSIDE,
                # 실제로 사라진 시점을 종료 시각으로 쓴다. 확인시간은 판정 지연이지
                # 점유의 일부가 아니다.
                exited_at=slot.visit.exit_candidate_at,
            )
            slot.closed_reported = True
        return slot.visit

    @staticmethod
    def _make_visit_id(
        physical_vehicle_id: PhysicalVehicleId, zone_id: ZoneId, entered_candidate_at: datetime
    ) -> ZoneVisitId:
        """결정론적 방문 ID. uuid4를 쓰면 같은 입력의 두 실행이 달라져 리플레이
        검증이 불가능해진다."""

        return ZoneVisitId(f"{physical_vehicle_id}:{zone_id}:{entered_candidate_at.isoformat()}")
```

파일 상단 임포트에 `from datetime import datetime`과 `from src.tracking.models import PhysicalVehicleId`가 이미 있는지 확인하고 없으면 추가한다(412가 `Protocol` 시그니처에 쓰고 있어 이미 있을 것이다).

- [ ] **Step 6: 테스트 통과 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_zone_visit_tracker.py -v
```

Expected: 20 passed

- [ ] **Step 7: 전체 테스트 확인**

```bash
cd hw/jetson && python -m pytest -v
```

Expected: Task 1~4의 테스트 전부 통과 (Task 1의 3개 + Task 2의 13개 + Task 3의 14개 + Task 4의 20개 = 50개)

- [ ] **Step 8: 커밋**

```bash
git add hw/jetson/src/parking/zone_visit_tracker.py hw/jetson/src/config/settings.py hw/jetson/.env.example hw/jetson/tests/conftest.py hw/jetson/tests/parking/test_zone_visit_tracker.py
git commit -m "feat(hw): 구역 방문 상태 머신 구현 (진입·이탈 hysteresis)"
```

---

## Task 5: 사건 축약기 (T-07a)

412가 `parking/incident_reducer.py`에 남긴 `Protocol`을 구현한다. `IncidentSignal`과 `IncidentTransition`은 412가 이미 정의했으므로 **이 Task는 A의 T-02를 기다리지 않는다.**

`incident_id`도 결정론적으로 만든다. 스펙 §8의 와이어 예시가 `"edge-generated-uuid"`라고 적었지만, 결정론 요구와 충돌하므로 키와 최초 관측 시각에서 파생시킨다. 백엔드는 멱등 upsert만 하면 되므로 값이 UUID 형식일 필요가 없다.

**Files:**
- Modify: `hw/jetson/src/parking/incident_reducer.py`
- Create: `hw/jetson/tests/parking/test_incident_reducer.py`

**Interfaces:**
- Consumes: `src.parking.models.{Incident, IncidentId, IncidentKey, IncidentSignal, IncidentState, IncidentTransition, IncidentTransitionType}`
- Produces:
  - `InMemoryIncidentReducer()`
  - `.reduce(signal: IncidentSignal) -> IncidentTransition | None`
  - `.snapshot() -> tuple[Incident, ...]` — 디버깅·오버레이용 읽기 전용 조회

- [ ] **Step 1: 실패 테스트 작성**

`hw/jetson/tests/parking/test_incident_reducer.py`:

```python
"""사건 축약 테스트. 중복 억제와 RESOLVE 생성이 핵심이다."""

from datetime import datetime, timedelta, timezone

from src.parking.models import (
    IncidentKey,
    IncidentSignal,
    IncidentState,
    IncidentTransitionType,
    ParkingEpisodeId,
    ZoneId,
    ZoneVisitId,
)
from src.parking.incident_reducer import InMemoryIncidentReducer
from src.tracking.models import PhysicalVehicleId

T0 = datetime(2026, 7, 31, 10, 0, 0, tzinfo=timezone.utc)
CAR = PhysicalVehicleId("pv-1")


def at(seconds: float) -> datetime:
    return T0 + timedelta(seconds=seconds)


def visit_key(rule_code: str = "DISABLED_ZONE_UNAUTHORIZED") -> IncidentKey:
    return IncidentKey(
        rule_code=rule_code,
        zone_visit_id=ZoneVisitId("visit-1"),
        zone_id=ZoneId(12),
    )


def episode_key(rule_code: str = "BAD_PARKING") -> IncidentKey:
    return IncidentKey(
        rule_code=rule_code,
        parking_episode_id=ParkingEpisodeId("episode-1"),
        zone_id=ZoneId(12),
    )


def signal(key: IncidentKey, *, matched: bool, confirmable: bool, seconds: float = 0.0) -> IncidentSignal:
    return IncidentSignal(
        key=key, matched=matched, confirmable=confirmable, observed_at=at(seconds)
    )


def test_candidate_produces_no_transition() -> None:
    """CANDIDATE는 Jetson 내부에만 유지한다."""
    reducer = InMemoryIncidentReducer()
    assert reducer.reduce(signal(visit_key(), matched=True, confirmable=False)) is None


def test_first_confirmable_match_produces_open() -> None:
    reducer = InMemoryIncidentReducer()
    transition = reducer.reduce(signal(visit_key(), matched=True, confirmable=True))
    assert transition is not None
    assert transition.transition_type is IncidentTransitionType.OPEN
    assert transition.incident.state is IncidentState.EDGE_CONFIRMED
    assert transition.incident.revision == 1
    assert transition.incident.confirmed_at == T0


def test_repeated_match_produces_no_duplicate() -> None:
    reducer = InMemoryIncidentReducer()
    key = visit_key()
    reducer.reduce(signal(key, matched=True, confirmable=True))
    assert reducer.reduce(signal(key, matched=True, confirmable=True, seconds=1)) is None
    assert reducer.reduce(signal(key, matched=True, confirmable=True, seconds=2)) is None


def test_candidate_then_confirmable_produces_single_open() -> None:
    """후보로 관측되던 사건이 확정 조건을 만족하면 그때 OPEN 한 번이 나간다."""
    reducer = InMemoryIncidentReducer()
    key = episode_key()
    assert reducer.reduce(signal(key, matched=True, confirmable=False)) is None
    transition = reducer.reduce(signal(key, matched=True, confirmable=True, seconds=600))
    assert transition.transition_type is IncidentTransitionType.OPEN
    # 최초 관측 시각은 후보 시점, 확정 시각은 확정 시점이다.
    assert transition.incident.first_observed_at == T0
    assert transition.incident.confirmed_at == at(600)


def test_unmatched_after_open_produces_resolve() -> None:
    reducer = InMemoryIncidentReducer()
    key = visit_key()
    reducer.reduce(signal(key, matched=True, confirmable=True))
    transition = reducer.reduce(signal(key, matched=False, confirmable=True, seconds=10))
    assert transition.transition_type is IncidentTransitionType.RESOLVE
    assert transition.incident.state is IncidentState.RESOLVED
    assert transition.incident.revision == 2
    assert transition.incident.resolved_at == at(10)


def test_resolve_is_produced_only_once() -> None:
    reducer = InMemoryIncidentReducer()
    key = visit_key()
    reducer.reduce(signal(key, matched=True, confirmable=True))
    assert reducer.reduce(signal(key, matched=False, confirmable=True, seconds=10)) is not None
    assert reducer.reduce(signal(key, matched=False, confirmable=True, seconds=11)) is None


def test_unmatched_candidate_produces_no_transition() -> None:
    """확정된 적 없는 후보가 사라지면 백엔드는 그 사건을 본 적이 없다."""
    reducer = InMemoryIncidentReducer()
    key = episode_key()
    reducer.reduce(signal(key, matched=True, confirmable=False))
    assert reducer.reduce(signal(key, matched=False, confirmable=False, seconds=5)) is None


def test_unmatched_unknown_key_produces_no_transition() -> None:
    reducer = InMemoryIncidentReducer()
    assert reducer.reduce(signal(visit_key(), matched=False, confirmable=True)) is None


def test_different_rules_are_independent() -> None:
    """동시 성립한 두 규칙 중 하나가 다른 하나를 가리지 않는다."""
    reducer = InMemoryIncidentReducer()
    a = reducer.reduce(signal(visit_key("EV_ZONE_UNAUTHORIZED"), matched=True, confirmable=True))
    b = reducer.reduce(signal(visit_key("EV_OVERSTAY"), matched=True, confirmable=True))
    assert a.transition_type is IncidentTransitionType.OPEN
    assert b.transition_type is IncidentTransitionType.OPEN
    assert a.incident.incident_id != b.incident.incident_id


def test_reopen_after_resolve_creates_new_incident() -> None:
    reducer = InMemoryIncidentReducer()
    key = visit_key()
    first = reducer.reduce(signal(key, matched=True, confirmable=True))
    reducer.reduce(signal(key, matched=False, confirmable=True, seconds=10))
    second = reducer.reduce(signal(key, matched=True, confirmable=True, seconds=20))
    assert second.transition_type is IncidentTransitionType.OPEN
    assert second.incident.incident_id != first.incident.incident_id
    assert second.incident.revision == 1


def test_incident_id_is_deterministic() -> None:
    ids = []
    for _ in range(2):
        reducer = InMemoryIncidentReducer()
        ids.append(reducer.reduce(signal(visit_key(), matched=True, confirmable=True)).incident.incident_id)
    assert ids[0] == ids[1]


def test_evidence_is_carried_into_incident_snapshot() -> None:
    reducer = InMemoryIncidentReducer()
    sig = IncidentSignal(
        key=visit_key(),
        matched=True,
        confirmable=True,
        observed_at=T0,
        evidence={"zonePresenceSeconds": 3.2, "isElectric": False},
    )
    reducer.reduce(sig)
    assert len(reducer.snapshot()) == 1
```

- [ ] **Step 2: 테스트가 실패하는 것을 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_incident_reducer.py -v
```

Expected: collection error — `ImportError: cannot import name 'InMemoryIncidentReducer'`

- [ ] **Step 3: 축약기 구현**

`hw/jetson/src/parking/incident_reducer.py`의 기존 `Protocol` 아래에 추가한다.

```python
from src.parking.models import (
    Incident,
    IncidentId,
    IncidentKey,
    IncidentSignal,
    IncidentState,
    IncidentTransition,
    IncidentTransitionType,
)


class InMemoryIncidentReducer:
    """규칙 신호를 중복 없는 사건 전이로 축약한다.

    CANDIDATE는 내부에만 유지하고 전이를 만들지 않는다. 같은 IncidentKey의
    반복 입력은 OPEN을 한 번만 만들고, 확정 조건이 사라지면 RESOLVE를 한 번
    만든다. 서로 다른 규칙·에피소드의 사건은 독립적으로 유지된다.
    """

    def __init__(self) -> None:
        self._incidents: dict[IncidentKey, Incident] = {}

    def reduce(self, signal: IncidentSignal) -> IncidentTransition | None:
        """OPEN/RESOLVE가 새로 생긴 경우에만 전이를 반환한다."""

        if signal.observed_at.tzinfo is None:
            raise ValueError("observed_at은 timezone-aware datetime이어야 합니다.")

        current = self._incidents.get(signal.key)

        if signal.matched:
            return self._on_match(signal, current)
        return self._on_unmatch(signal, current)

    def snapshot(self) -> tuple[Incident, ...]:
        """현재 유지 중인 사건을 읽기 전용으로 반환한다. 판정에 영향을 주지 않는다."""

        return tuple(self._incidents.values())

    def _on_match(self, signal: IncidentSignal, current: Incident | None) -> IncidentTransition | None:
        if current is None or current.state is IncidentState.RESOLVED:
            # 해소된 사건과 같은 키로 다시 성립하면 새 사건이다. 재사용하면
            # revision이 계속 자라 백엔드가 두 사건을 구분할 수 없다.
            first_observed_at = signal.observed_at
            incident = Incident(
                incident_id=self._make_incident_id(signal.key, first_observed_at),
                key=signal.key,
                state=IncidentState.CANDIDATE,
                revision=0,
                first_observed_at=first_observed_at,
            )
        else:
            incident = current

        if incident.state is IncidentState.EDGE_CONFIRMED:
            # 이미 확정해 발행했다. 중복 발행하지 않는다.
            self._incidents[signal.key] = incident
            return None

        if not signal.confirmable:
            # 내부 후보로만 유지한다. Backend로 나가지 않는다.
            self._incidents[signal.key] = incident
            return None

        confirmed = Incident(
            incident_id=incident.incident_id,
            key=incident.key,
            state=IncidentState.EDGE_CONFIRMED,
            revision=incident.revision + 1,
            first_observed_at=incident.first_observed_at,
            confirmed_at=signal.observed_at,
        )
        self._incidents[signal.key] = confirmed
        return IncidentTransition(
            transition_type=IncidentTransitionType.OPEN, incident=confirmed
        )

    def _on_unmatch(self, signal: IncidentSignal, current: Incident | None) -> IncidentTransition | None:
        if current is None:
            return None

        if current.state is IncidentState.CANDIDATE:
            # Backend가 본 적 없는 후보다. 조용히 버린다.
            del self._incidents[signal.key]
            return None

        if current.state is IncidentState.RESOLVED:
            # 이미 해소를 알렸다.
            return None

        resolved = Incident(
            incident_id=current.incident_id,
            key=current.key,
            state=IncidentState.RESOLVED,
            revision=current.revision + 1,
            first_observed_at=current.first_observed_at,
            confirmed_at=current.confirmed_at,
            resolved_at=signal.observed_at,
        )
        self._incidents[signal.key] = resolved
        return IncidentTransition(
            transition_type=IncidentTransitionType.RESOLVE, incident=resolved
        )

    @staticmethod
    def _make_incident_id(key: IncidentKey, first_observed_at: datetime) -> IncidentId:
        """결정론적 사건 ID. 스펙 §8 와이어 예시는 UUID를 적었지만 결정론
        요구와 충돌한다 — 백엔드는 멱등 upsert만 하므로 형식은 자유다."""

        scope = key.parking_episode_id or key.zone_visit_id or "no-scope"
        return IncidentId(f"{key.rule_code}:{scope}:{first_observed_at.isoformat()}")
```

파일 상단에 `from datetime import datetime`을 추가한다.

- [ ] **Step 4: 테스트 통과 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/test_incident_reducer.py -v
```

Expected: 12 passed

Note: `IncidentKey`를 `physical_vehicle_id` 없이 만드는 테스트라 A의 T-02(§4.3)가 그 필드를 제거해야 통과한다. **T-02가 아직 안 끝났으면 이 Task의 테스트가 `TypeError: missing required argument`로 실패한다.** 그 경우 Step 1의 `visit_key`/`episode_key`에 `physical_vehicle_id=CAR`를 임시로 넣고, T-02 머지 후 제거하는 커밋을 따로 만든다.

- [ ] **Step 5: 커밋**

```bash
git add hw/jetson/src/parking/incident_reducer.py hw/jetson/tests/parking/test_incident_reducer.py
git commit -m "feat(hw): 사건 축약기 구현 (중복 억제 및 OPEN/RESOLVE 전이)"
```

---

## Task 6: 전용구역 무자격 진입 규칙 (T-07b)

**⚠ 이 Task는 A의 T-02가 `parking/rules/models.py`에 `RuleContext`를 만든 뒤에 시작한다.** 그 전까지는 Task 5까지 완료하고 대기한다.

A에게 필요한 `RuleContext` 필드는 아래 `Consumes`에 적었다. T-02 착수 전에 이 목록을 전달할 것.

규칙은 순수 함수다. 상태를 보관하지 않고 `IncidentSignal`만 반환한다. `matched=false`도 반환해야 `IncidentReducer`가 `RESOLVE`를 만들 수 있다.

**Files:**
- Modify: `hw/jetson/src/parking/rules/restricted_zone.py`
- Create: `hw/jetson/tests/parking/rules/test_restricted_zone.py`

**Interfaces:**
- Consumes: `src.parking.rules.models.RuleContext` — 이 규칙이 읽는 필드는 `vehicle: PhysicalVehicleSnapshot`, `vehicle_context: VehicleContext | None`, `active_zone_visits: tuple[ZoneVisit, ...]`, `zones: ZoneRegistry`, `observed_at: datetime`
- Produces: `evaluate(context: RuleContext) -> tuple[IncidentSignal, ...]`
  - 규칙 코드는 `"DISABLED_ZONE_UNAUTHORIZED"`와 `"EV_ZONE_UNAUTHORIZED"` 두 개

- [ ] **Step 1: 실패 테스트 작성**

`hw/jetson/tests/parking/rules/test_restricted_zone.py`:

```python
"""전용구역 무자격 진입 규칙 테스트.

핵심 규약 세 개를 고정한다.
- 10분 주차 완료를 기다리지 않는다 (ZoneVisit이 INSIDE면 판정)
- 자격 정보가 None이면 confirmable=false (정보 없음을 무자격으로 보지 않는다)
- 자격이 있으면 matched=false를 반환해 RESOLVE 경로를 열어 둔다
"""

from datetime import datetime, timezone

from src.parking.geometry import NormalizedPolygon
from src.parking.models import ZoneId, ZoneVisit, ZoneVisitState
from src.parking.rules.models import RuleContext
from src.parking.rules.restricted_zone import evaluate
from src.parking.zone_registry import ParkingZone, ZoneRegistry, ZoneType
from src.tracking.models import (
    BoundingBox,
    MotionSignal,
    PhysicalVehicleId,
    PhysicalVehicleSnapshot,
    TrackSegmentId,
    VehicleContext,
)

T0 = datetime(2026, 7, 31, 10, 0, 0, tzinfo=timezone.utc)
CAR = PhysicalVehicleId("pv-1")
SQUARE = NormalizedPolygon(((0.1, 0.1), (0.3, 0.1), (0.3, 0.3), (0.1, 0.3)))


def make_zone(zone_id: int, zone_type: ZoneType) -> ParkingZone:
    return ParkingZone(
        zone_id=ZoneId(zone_id),
        zone_number=f"Z-{zone_id}",
        zone_type=zone_type,
        polygon=SQUARE,
        allowed_minutes=60.0 if zone_type in (ZoneType.EV_FAST, ZoneType.EV_SLOW) else None,
    )


def make_visit(zone_id: int, state: ZoneVisitState = ZoneVisitState.INSIDE) -> ZoneVisit:
    return ZoneVisit(
        visit_id=f"visit-{zone_id}",
        physical_vehicle_id=CAR,
        zone_id=ZoneId(zone_id),
        state=state,
        entered_candidate_at=T0,
        entered_at=T0 if state is ZoneVisitState.INSIDE else None,
    )


def make_context(
    zones: list[ParkingZone],
    visits: list[ZoneVisit],
    context: VehicleContext | None,
) -> RuleContext:
    snapshot = PhysicalVehicleSnapshot(
        physical_vehicle_id=CAR,
        track_segment_id=TrackSegmentId(1),
        bbox=BoundingBox(0.15, 0.15, 0.25, 0.25),
        confidence=0.9,
        motion_signal=MotionSignal.STATIONARY,
        observed_at=T0,
        context=context,
    )
    return RuleContext(
        vehicle=snapshot,
        vehicle_context=context,
        active_zone_visits=tuple(visits),
        parking_episode=None,
        parking_assignment=None,
        zones=ZoneRegistry(zones),
        observed_at=T0,
    )


NON_DISABLED = VehicleContext(
    parking_session_id=1, vehicle_id=1, is_electric=False, is_disabled_vehicle=False
)
DISABLED = VehicleContext(
    parking_session_id=1, vehicle_id=1, is_electric=False, is_disabled_vehicle=True
)
ELECTRIC = VehicleContext(
    parking_session_id=1, vehicle_id=1, is_electric=True, is_disabled_vehicle=False
)
UNKNOWN_CONTEXT = VehicleContext(
    parking_session_id=None, vehicle_id=None, is_electric=None, is_disabled_vehicle=None
)


def find(signals, rule_code):
    return next(s for s in signals if s.key.rule_code == rule_code)


def test_non_disabled_vehicle_in_disabled_zone_is_confirmable() -> None:
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)], [make_visit(1)], NON_DISABLED
    ))
    signal = find(signals, "DISABLED_ZONE_UNAUTHORIZED")
    assert signal.matched is True
    assert signal.confirmable is True
    assert signal.key.zone_visit_id == "visit-1"
    assert signal.key.zone_id == ZoneId(1)


def test_does_not_wait_for_parking_confirmation() -> None:
    """parking_episode가 None이어도 확정된다 — 10분을 기다리지 않는다."""
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)], [make_visit(1)], NON_DISABLED
    ))
    assert find(signals, "DISABLED_ZONE_UNAUTHORIZED").confirmable is True


def test_disabled_vehicle_in_disabled_zone_is_not_matched() -> None:
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)], [make_visit(1)], DISABLED
    ))
    assert find(signals, "DISABLED_ZONE_UNAUTHORIZED").matched is False


def test_unknown_qualification_is_not_confirmable() -> None:
    """정보를 못 얻은 것을 무자격으로 간주하면 안 된다."""
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)], [make_visit(1)], UNKNOWN_CONTEXT
    ))
    signal = find(signals, "DISABLED_ZONE_UNAUTHORIZED")
    assert signal.matched is True
    assert signal.confirmable is False


def test_missing_vehicle_context_is_not_confirmable() -> None:
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)], [make_visit(1)], None
    ))
    assert find(signals, "DISABLED_ZONE_UNAUTHORIZED").confirmable is False


def test_non_electric_vehicle_in_ev_zone_is_confirmable() -> None:
    signals = evaluate(make_context(
        [make_zone(2, ZoneType.EV_FAST)], [make_visit(2)], NON_DISABLED
    ))
    signal = find(signals, "EV_ZONE_UNAUTHORIZED")
    assert signal.matched is True
    assert signal.confirmable is True


def test_electric_vehicle_in_ev_zone_is_not_matched() -> None:
    signals = evaluate(make_context(
        [make_zone(2, ZoneType.EV_SLOW)], [make_visit(2)], ELECTRIC
    ))
    assert find(signals, "EV_ZONE_UNAUTHORIZED").matched is False


def test_general_zone_produces_no_signal() -> None:
    signals = evaluate(make_context(
        [make_zone(3, ZoneType.GENERAL)], [make_visit(3)], NON_DISABLED
    ))
    assert signals == ()


def test_entering_visit_produces_no_signal() -> None:
    """진입 확인이 끝나지 않은 방문은 판정 대상이 아니다."""
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED)],
        [make_visit(1, ZoneVisitState.ENTERING)],
        NON_DISABLED,
    ))
    assert signals == ()


def test_two_restricted_zones_produce_two_signals() -> None:
    signals = evaluate(make_context(
        [make_zone(1, ZoneType.DISABLED), make_zone(2, ZoneType.EV_FAST)],
        [make_visit(1), make_visit(2)],
        NON_DISABLED,
    ))
    assert len(signals) == 2
    assert {s.key.rule_code for s in signals} == {
        "DISABLED_ZONE_UNAUTHORIZED", "EV_ZONE_UNAUTHORIZED"
    }


def test_evidence_includes_qualification_flags() -> None:
    signals = evaluate(make_context(
        [make_zone(2, ZoneType.EV_FAST)], [make_visit(2)], NON_DISABLED
    ))
    evidence = find(signals, "EV_ZONE_UNAUTHORIZED").evidence
    assert evidence["isElectric"] is False
    assert evidence["zoneType"] == "EV_FAST"
```

- [ ] **Step 2: 테스트가 실패하는 것을 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/rules/test_restricted_zone.py -v
```

Expected: collection error — `ImportError: cannot import name 'evaluate'`

- [ ] **Step 3: 규칙 구현**

`hw/jetson/src/parking/rules/restricted_zone.py`:

```python
"""전용구역(장애인/전기차) 무자격 진입 판정.

상태를 보관하지 않는 순수 함수다. `ZoneVisit`이 `INSIDE`이면 판정하고 주차
완료(600초)를 기다리지 않는다 — 진입 자체가 위반 요건이다.

자격 정보(`is_disabled_vehicle`/`is_electric`)가 `None`이면 `matched=True`로
두되 `confirmable=False`를 반환한다. "정보를 못 얻음"을 "무자격"으로 간주하면
번호판 매칭이 실패한 차량이 전부 위반으로 통보된다.

자격이 확인돼 위반이 아닌 경우에는 `matched=False`를 반환한다. 이 신호가
없으면 `IncidentReducer`가 이미 열린 사건을 RESOLVE로 닫을 수 없다.
"""

from __future__ import annotations

from src.parking.models import (
    IncidentKey,
    IncidentSignal,
    ZoneVisit,
    ZoneVisitState,
)
from src.parking.rules.models import RuleContext
from src.parking.zone_registry import EV_ZONE_TYPES, ParkingZone, ZoneType

DISABLED_ZONE_UNAUTHORIZED = "DISABLED_ZONE_UNAUTHORIZED"
EV_ZONE_UNAUTHORIZED = "EV_ZONE_UNAUTHORIZED"


def evaluate(context: RuleContext) -> tuple[IncidentSignal, ...]:
    """INSIDE인 전용구역 방문마다 신호 하나를 만든다."""

    signals: list[IncidentSignal] = []
    for visit in context.active_zone_visits:
        if visit.state is not ZoneVisitState.INSIDE:
            continue
        zone = context.zones.get(visit.zone_id)
        signal = _evaluate_zone(context, visit, zone)
        if signal is not None:
            signals.append(signal)
    return tuple(signals)


def _evaluate_zone(
    context: RuleContext, visit: ZoneVisit, zone: ParkingZone
) -> IncidentSignal | None:
    if zone.zone_type is ZoneType.DISABLED:
        rule_code = DISABLED_ZONE_UNAUTHORIZED
        qualified = None if context.vehicle_context is None else context.vehicle_context.is_disabled_vehicle
        evidence_key = "isDisabledVehicle"
    elif zone.zone_type in EV_ZONE_TYPES:
        rule_code = EV_ZONE_UNAUTHORIZED
        qualified = None if context.vehicle_context is None else context.vehicle_context.is_electric
        evidence_key = "isElectric"
    else:
        return None

    # 자격이 확인되고 자격이 있으면 위반이 아니다 — matched=False로 RESOLVE를 연다.
    matched = qualified is not True
    # 자격을 모르면 확정하지 않는다. 백엔드 조회 재시도 동안 후보로만 유지된다.
    confirmable = qualified is False

    return IncidentSignal(
        key=IncidentKey(
            rule_code=rule_code,
            zone_visit_id=visit.visit_id,
            zone_id=visit.zone_id,
        ),
        matched=matched,
        confirmable=confirmable,
        observed_at=context.observed_at,
        evidence={
            evidence_key: qualified,
            "zoneType": zone.zone_type.value,
            "zoneNumber": zone.zone_number,
            "zoneVisitEnteredAt": None if visit.entered_at is None else visit.entered_at.isoformat(),
        },
    )
```

`matched`와 `confirmable`의 조합이 세 가지인 점을 확인한다. 자격 없음 → `(True, True)` 확정. 자격 미확인 → `(True, False)` 후보. 자격 있음 → `(False, False)` 해소 신호. `IncidentReducer._on_unmatch`는 `confirmable`을 보지 않으므로 마지막 조합이 RESOLVE를 정상적으로 만든다.

- [ ] **Step 4: 테스트 통과 확인**

```bash
cd hw/jetson && python -m pytest tests/parking/rules/test_restricted_zone.py -v
```

Expected: 11 passed

- [ ] **Step 5: 전체 테스트 확인**

```bash
cd hw/jetson && python -m pytest -v
```

Expected: 73 passed (Task 1의 3 + Task 2의 13 + Task 3의 14 + Task 4의 20 + Task 5의 12 + Task 6의 11)

- [ ] **Step 6: 커밋**

```bash
git add hw/jetson/src/parking/rules/restricted_zone.py hw/jetson/tests/parking/rules/test_restricted_zone.py
git commit -m "feat(hw): 전용구역 무자격 진입 규칙 구현"
```

---

## 스펙 회귀 시나리오 대응

스펙 §8의 10개 중 이 계획이 닫는 것은 아래 세 개다. 나머지는 T-09(`ParkingEpisodeTracker`)와 T-19 범위다.

| 스펙 시나리오 | 이 계획의 테스트 |
|---|---|
| 4. 무자격 차량 전용구역 진입 — 600초 대기 없음 | `test_does_not_wait_for_parking_confirmation` |
| 5. 자격 정보 `None` — 미발행 | `test_unknown_qualification_is_not_confirmable`, `test_missing_vehicle_context_is_not_confirmable` |
| 9. 확정 사건의 조건 소멸 — `RESOLVE` 1회 | `test_unmatched_after_open_produces_resolve`, `test_resolve_is_produced_only_once` |
| 10. 서로 다른 규칙 동시 성립 — 상호 마스킹 없음 | `test_different_rules_are_independent` |

시나리오 8(인접 주차면 후진 주차로 전용구역 일시 침범)은 `test_absent_during_entering_discards_candidate`가 상태 머신 수준에서 방어하지만, **실제 오탐 여부는 `zone_entry_confirm_seconds` 값에 달려 있어 T-18의 실측 없이는 닫히지 않는다.** 이 계획은 그 값을 필수 설정으로 노출하는 것까지만 한다.

## A 체인에 전달할 것

Task 6 착수 전에 A에게 넘겨야 하는 정보다.

1. **`RuleContext` 필드** — `vehicle: PhysicalVehicleSnapshot`, `vehicle_context: VehicleContext | None`, `active_zone_visits: tuple[ZoneVisit, ...]`, `parking_episode: ParkingEpisode | None`, `parking_assignment: ParkingAssignment | None`, `zones: ZoneRegistry`, `observed_at: datetime`. `zones`의 타입이 `src.parking.zone_registry.ZoneRegistry`임을 알려야 A가 임포트를 맞출 수 있다
2. **`IncidentKey`에서 `physical_vehicle_id` 제거**(스펙 §4.3) — Task 5의 테스트가 이에 의존한다. 412 작성자 확인이 아직이면 Task 5 Step 1의 주석대로 임시 대응한다
3. **`BoundingBox.__post_init__` 검증 추가** — B는 `tracking/models.py`를 건드리지 않으므로 A가 해야 한다. baseline `:181-186`의 검증(0~1 범위, `x2>x1`, `y2>y1`)을 옮기면 된다
4. **`camera_id`** — B의 어떤 코드도 `camera_id`를 읽지 않으므로 A가 자유롭게 진행해도 된다
