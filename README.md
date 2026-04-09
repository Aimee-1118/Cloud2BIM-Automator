<p align="center">
  <h1 align="center">Cloud2BIM Automator</h1>
  <p align="center">
    <strong>Raw Point Cloud &rarr; Semantic USD Stage, One Command.</strong>
  </p>
  <p align="center">
    실내 건축 포인트 클라우드 스캔을 시맨틱 속성이 부여된 BIM-ready USD 모델로 자동 변환하는 오프라인 CLI 파이프라인
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.11-blue?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/PyTorch-2.3-ee4c2c?logo=pytorch&logoColor=white" alt="PyTorch 2.3">
  <img src="https://img.shields.io/badge/CUDA-12.1-76b900?logo=nvidia&logoColor=white" alt="CUDA 12.1">
  <img src="https://img.shields.io/badge/USD-24.x-00bfff" alt="USD 24.x">
  <img src="https://img.shields.io/badge/PCL-1.13-green" alt="PCL 1.13">
  <img src="https://img.shields.io/badge/Open3D-0.18-orange" alt="Open3D 0.18">
  <img src="https://img.shields.io/badge/license-proprietary-lightgrey" alt="License">
</p>

---

## Overview

**Cloud2BIM Automator**는 MEDISC 디지털 트윈 워크플로우에서 수동 재구성(manual reconstruction) 병목을 제거하기 위해 설계된 파이프라인입니다. `.pcd` 또는 `.xyz` 스캔 파일 하나를 입력하면, 딥러닝 기반 시맨틱 세그먼테이션부터 메쉬 재구성, USD 직렬화까지 전 과정을 **단일 CLI 명령**으로 자동 처리합니다.

```
c2b run --stage all --input scan.pcd
```

> **Target:** MEDISC 연구실 단일 건물 파일럿 &middot; **Runtime:** Air-gapped WSL2 Ubuntu 22.04 on Windows 11 &middot; **GPU:** RTX 3060 Laptop (6GB VRAM)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **7-Stage DAG Pipeline** | Preprocessing &rarr; Semantic Segmentation &rarr; Instance Separation &rarr; Primitive Extraction &rarr; Mesh Reconstruction &rarr; USD Serialization &rarr; QA Report |
| **PointTransformerV3** | Pointcept PTv3 + ScanNet200 checkpoint 기반 시맨틱 세그먼테이션, FP16 mixed precision |
| **Complete Offline** | 런타임 네트워크 접근 완전 차단. 모든 의존성은 사전 스테이징 |
| **Idempotent Re-entry** | Artifact hash 기반 스킵 로직으로 실패 지점부터 재개 가능 |
| **USD-native Output** | `c2b:` 네임스페이스 커스텀 속성 (UUID, semantic class, confidence, AABB) 포함 |
| **Visual Verification** | 모든 스테이지에 Open3D 뷰어 내장 &mdash; `c2b view <stage>` |
| **Automated QA** | 토폴로지/지오메트리 검증 + PDF 리포트 자동 생성 |

---

## Architecture

```
                          ┌─────────────┐
                          │  .pcd / .xyz │
                          └──────┬──────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Stage 1: Preprocessing │
                    │  Tiling · Downsample     │
                    │  Gravity Align · Denoise │
                    └────────────┬─────────────┘
                                 │  PCD binary_compressed
                    ┌────────────▼────────────┐
                    │  Stage 2: Segmentation   │
                    │  PTv3 FP16 Inference     │
                    │  Logits Merge · Clutter  │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Stage 3: Instancing     │
                    │  Euclidean Cluster       │
                    │  Region Grow · UUID Reg  │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Stage 4: Primitives     │
                    │  RANSAC Plane · Merge    │
                    │  Boundary · Openings     │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Stage 5: Reconstruction │
                    │  Alpha-shape + Extrusion │
                    │  2-Manifold Validation   │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Stage 6: USD Export     │
                    │  UsdGeom.Mesh + c2b:*    │
                    │  Schema Metadata         │
                    └────────────┬─────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Stage 7: QA Report      │
                    │  Topology · Geometry     │
                    │  PDF (Pretendard)        │
                    └──────────────────────────┘
```

모든 스테이지 간 통신은 **파일 시스템 기반**(`data/interim/`)으로 이루어지며, 각 스테이지의 I/O 스키마는 `stage_contracts.py`의 Pydantic 모델로 정의됩니다.

---

## Project Structure

```
cloud2bim_automator/
├── configs/                    # YAML 설정 (PTv3 추론, USD 스키마, 클래스 분류)
├── src/c2b/
│   ├── io/                    # 포맷 변환, 아티팩트 저장소
│   ├── preprocess/            # 타일링, 다운샘플링, 중력 정렬, 노이즈 제거
│   ├── segmentation/          # PTv3 추론 엔진, 클러터 필터
│   ├── instancing/            # 인스턴스 분리, UUID 레지스트리
│   ├── primitives/            # RANSAC 평면, 병합, 경계, 개구부 탐지
│   ├── reconstruction/        # 메쉬 재구성 (fallback + PolyFit)
│   ├── usd/                   # USD Stage 빌더
│   ├── qa/                    # 토폴로지·지오메트리 검증, PDF 리포트
│   ├── viz/                   # Open3D 시각화 레이어
│   └── pipeline/              # 오케스트레이터, 계약, CLI
├── data/                      # raw / interim / output / qa (Git 미추적)
├── third_party/               # Pointcept, PolyFit, 폰트 (오프라인 스테이징)
├── scripts/                   # 환경 설정, 스파이크 스크립트, 벤치마크
├── tests/                     # unit / property / viz / fixtures
├── docs/                      # PRD, Tech Design, Architecture
└── agent_docs/                # AI 에이전트용 컨텍스트 문서
```

---

## Quick Start

### Prerequisites

- Windows 11 + WSL2 Ubuntu 22.04
- NVIDIA GPU (CUDA 12.1 compatible, 6GB+ VRAM)
- Miniforge (conda-forge)

### Installation

```bash
# WSL2 환경 프로비저닝 (일괄 자동화)
./scripts/setup_wsl.sh

# 또는 수동 설치:
mamba env create -f environment.yml
mamba activate c2b
pip install uv
uv pip install -e ".[dev]"

# 모델 가중치 & 서드파티 바이너리 사전 다운로드 (네트워크 필요)
python scripts/stage_weights.py

# Pre-commit 훅 설치
pre-commit install
```

> `stage_weights.py` 실행 후에는 **네트워크 접근이 불필요**합니다. Air-gapped 환경에서 완전 동작합니다.

### Usage

```bash
# 전체 파이프라인 실행
c2b run --stage all --input data/raw/scan.pcd

# 특정 스테이지만 실행
c2b run --stage segmentation

# 강제 재실행 (캐시 무시)
c2b run --stage all --input scan.pcd --force

# 스테이지 출력 시각화
c2b view segmentation --input data/interim/semantic/labeled.pcd
```

---

## Tech Stack

| Category | Technology | Version |
|----------|-----------|---------|
| **Language** | Python | 3.11 |
| **Deep Learning** | PyTorch + Pointcept (PTv3) | 2.3 / ScanNet200 |
| **Point Cloud** | PCL (via pclpy) | 1.13 |
| **3D Visualization** | Open3D | 0.18 |
| **Scene Description** | usd-core (pxr) | 24.x |
| **Geometry** | CGAL, trimesh | 5.6, 4.x |
| **Schema** | Pydantic v2 | strict mode |
| **Linting** | ruff | 0.6 |
| **Type Check** | mypy --strict | 1.11 |
| **Testing** | pytest, hypothesis, pytest-snapshot | 8.x, 6.x |
| **Package Mgmt** | uv + mamba (hybrid) | latest |
| **Reporting** | ReportLab + Pretendard | 4.x |

---

## Quality Gates

모든 PR은 다음 자동화된 품질 게이트를 통과해야 합니다:

- **Stage Contract Conformance** &mdash; Pydantic 스키마 준수
- **Idempotency Check** &mdash; 동일 입력 = byte-identical 출력
- **Visualization Coverage** &mdash; 모든 스테이지에 뷰어 존재
- **Type Strictness** &mdash; `mypy --strict` zero errors
- **Property-based Invariants** &mdash; hypothesis 기반 기하학적 불변성 검증
- **Visual Regression** &mdash; pytest-snapshot 기반 렌더링 비교
- **Offline Invariant** &mdash; 런타임 경로에 네트워크 의존성 없음

### Quantitative Targets

| Metric | Target |
|--------|--------|
| Wall Volumetric IoU | &ge; 0.75 |
| Hausdorff 95th %ile | &le; 50mm |
| Slab Normal RMS | &le; 2&deg; |
| 2-Manifold Mesh Ratio | &ge; 0.95 |
| Self-intersection Ratio | &le; 1% |
| UUID Preservation | 100% |
| Semantic Coverage | 100% |

---

## Development

```bash
# 유닛 테스트
pytest tests/unit

# Property-based 테스트
pytest tests/property

# 시각적 회귀 테스트
pytest tests/viz

# 포매팅 & 린트
ruff format src/ tests/
ruff check src/ tests/ --fix

# 타입 체크
mypy --strict src/
```

Pre-commit 훅이 모든 커밋에서 `ruff format` &rarr; `ruff check` &rarr; `mypy --strict` &rarr; `pytest tests/unit` &rarr; `pytest tests/viz`를 자동 실행합니다.

---

## Roadmap

| Phase | Period | Milestone |
|-------|--------|-----------|
| **Week 1** | Risk Spikes | PTv3 검증, USD 스모크 테스트, PolyFit fallback 타당성 |
| **Weeks 2-3** | Core Pipeline | 전처리 + 시맨틱 세그먼테이션 + 클러터 분리 |
| **Weeks 4-5** | Geometry | 인스턴스 분리 + RANSAC + 메쉬 재구성 |
| **Week 6** | Serialization | USD Stage 직렬화 + 속성 보존 |
| **Week 7** | QA | 토폴로지/지오메트리 검증 + PDF 리포트 |
| **Week 8** | Pilot | 파일럿 데이터 E2E + 교수 검수 + 팀 통합 리뷰 |
| **Post-MVP** | Backlog | PolyFit BILP, GNN Refiner, IFC4, DXF Prior |

---

## Team

| Role | Member | Responsibility |
|------|--------|---------------|
| **Pipeline Lead** | Amiee | 아키텍처, 스테이지 계약, 전체 파이프라인 |
| **PI** | Prof. Gong Hyun-jung | 연구 총괄 및 검수 |
| **Spatial Modeling** | 나현 | 공간 모델링 운영 효율화 |
| **Object Tracking** | 승재 | 객체 트래킹 (클러터 PCD 인터페이스) |
| **Integration** | 서이 | 통합 관리 시스템 (USD 스키마 소비) |

---

## License

This project is proprietary to MEDISC, Prof. Gong Hyun-jung Lab, Myongji University.

---

<p align="center">
  <sub>Built for MEDISC Digital Twin Workflow &middot; Offline-first &middot; Deterministic &middot; Verifiable</sub>
</p>
