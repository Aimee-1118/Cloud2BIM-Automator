# Technical Design Document: Cloud2BIM Automator MVP

## Executive Summary

**System:** Cloud2BIM Automator
**Version:** MVP 1.0
**Owner:** Amiee (MEDISC, Prof. Gong Hyun-jung)
**Pilot Target:** MEDISC 연구실 공간
**Architecture Pattern:** 단일 프로세스 **stage DAG monolith**, 파일시스템 기반 재진입성
**Estimated Effort:** 8 person-weeks (1인 주도 + Claude Code/Cursor 에이전트 병행)

본 시스템은 **Pointcept PointTransformerV3**를 의미분할 엔진으로 채택하고 **PCL**로 저수준 기하 연산을, **PolyFit**으로 평면 지배 매시 재구성을, **usd-core**로 최종 씬 직렬화를 수행하는 **완전 오프라인 CLI 파이프라인**이다. MVP는 MEDISC 연구실 점군을 입력으로 받아 **인스턴스 UUID와 의미 클래스가 보존된 USD Stage**를 산출하며, 이 산출물은 디지털트윈 팀(나현·승재·서이)의 다운스트림 모듈에 **파이프라인 간 데이터 계약**으로 연결된다.

## Architecture Overview

### High-Level Architecture

```mermaid
graph TB
    A[XYZ/PCD Input] --> B[Preprocess Stage]
    B --> C[Semantic Segmentation<br/>PTv3 FP16]
    C --> D[Clutter Filter]
    D --> E[Instance Separation<br/>PCL]
    E --> F[Primitive Extraction<br/>RANSAC Planes]
    F --> G[Primitive Graph]
    G --> H[Mesh Reconstruction<br/>PolyFit + Fallback]
    H --> I[USD Stage Writer]
    I --> J[QA Report]

    D -.clutter points.-> K[data/semantic/clutter/]
    K -.handoff.-> L[승재 Object Tracking Module]
    I -.USD schema.-> M[서이 Integration System]

    subgraph "Visualization Layer (Parallel)"
        V1[view_semantic]
        V2[view_instances]
        V3[view_primitives]
        V4[view_mesh]
        V5[view_bim_overlay]
    end

    C -.artifact.-> V1
    E -.artifact.-> V2
    F -.artifact.-> V3
    H -.artifact.-> V4
    I -.artifact.-> V5
```

### Deployment Topology

MVP는 **Windows 11 호스트 + WSL2 Ubuntu 22.04**의 **이중 런타임**으로 운용된다. **파이프라인 실행**(PTv3 추론, PCL·CGAL·PolyFit·IfcOpenShell·usd-core 네이티브 바이너리)은 WSL2 내부에서 수행되며, **Open3D 시각화 레이어**는 Windows 네이티브 Python이 동일한 PCD/USD 파일을 읽어 병렬 실행한다. 이 분리는 **CUDA 패스스루를 활용한 GPU 가속**과 **apt/conda-forge 기반 네이티브 빌드 안정성**을 동시에 확보하면서, Open3D의 Windows 네이티브 뷰어 경험을 유지한다.

## Tech Stack Decision

### Core Runtime

**Python 3.11**을 단일 런타임으로 채택한다. 대안으로 C++ 기반 성능 지향 구현을 고려할 수 있으나, **Pointcept가 PyTorch 생태계에 강결합**되어 있고 PCL·PolyFit·IfcOpenShell·usd-core가 모두 성숙한 Python 바인딩을 제공하므로 **언어 통일이 빌드 복잡도와 에이전트 생산성 양면에서 우위**다. Python 런타임 내부에서 GIL 병목이 발생하는 지점(타일 병렬 추론)은 **torch.multiprocessing**으로 우회한다.

### Semantic Segmentation Engine

**Pointcept PointTransformerV3**의 **ScanNet v2 사전학습 체크포인트**를 기본값으로 사용한다. 대안으로 **Stratified Transformer**(더 낮은 VRAM 요구) 또는 **MinkowskiNet**(sparse convolution 기반)이 존재하지만, PTv3는 **state-of-the-art 정확도와 xCPE(extended conditional positional encoding) 기반 효율성**을 겸비하며 연구실 환경이 **S3DIS·ScanNet의 도메인 분포에 근접**하여 파인튜닝 없이 zero-shot 수준 성능을 기대할 수 있다. **트레이드오프**는 6GB VRAM 제약 하에서 **voxel size 5cm·타일당 40k~80k 포인트·FP16 혼합정밀도·batch size 1**이라는 공격적 축소가 강제된다는 점이며, 이는 `configs/ptv3_inference.yaml`에 불변 제약으로 고정된다.

### Geometric Primitive Engine

**PCL 1.13** (Python 바인딩 `pclpy` 또는 `python-pcl`)을 **voxel downsampling**, **Statistical Outlier Removal**, **RANSAC plane segmentation**, **Euclidean Cluster Extraction**의 표준 구현체로 사용한다. 대안으로 **Open3D의 내장 RANSAC**이 빌드 측면에서 단순하지만, PCL의 **SAC 모델 다양성과 region growing 알고리즘의 성숙도**가 프리미티브 추출 단계의 품질을 직접적으로 결정하므로 빌드 복잡도를 감수할 가치가 있다. PCL 빌드는 **conda-forge 바이너리**로 해결하여 WSL2 내부에서 컴파일 부담을 제거한다.

### Mesh Reconstruction

**PolyFit**을 평면 지배 객체(벽·바닥·천장)의 주 재구성 엔진으로 사용하되, **BILP solver 타임아웃 또는 실패 시 alpha-shape 경계 + 법선 방향 두께 압출**을 폴백 경로로 코어에 내장한다. 이 이중화는 Q9에서 식별한 **PolyFit 확장성 리스크**를 구조적으로 완화하며, `reconstruction/mesh_validator.py`가 **품질 게이트**로 작동해 두 경로 중 유효한 산출물을 선택한다. **CGAL 5.6**이 PolyFit의 전제 의존성으로 동반된다.

### BIM/Scene Serialization

**usd-core 24.x**(`pxr.Usd`, `pxr.UsdGeom`)를 **Must-have 출력 경로**로 채택하며, Prim 계층에 **`c2b:instance_uuid`·`c2b:semantic_class`·`c2b:confidence`** 같은 네임스페이스드 custom attribute를 부여하여 **인스턴스 메타데이터 100% 보존**을 달성한다. **IfcOpenShell 0.7**을 통한 IFC4 출력은 **Could-have**로 분류되어 USD Stage의 후방 변환 경로로 배치하며, MVP 범위에서는 인터페이스만 정의하고 구현은 Phase 2로 이관한다.

### Visualization Layer

**Open3D 0.18**을 시각화 표준으로 채택한다. `viz/core/viewer.py`가 `open3d.visualization.Visualizer`를 래핑하여 **결정론적 팔레트(HSV 황금각 분할)·키 바인딩(1/2/3 색상 모드, B 바운딩박스, G 그리드, S 스크린샷, C 카메라 프리셋)·오프스크린 EGL 렌더링**을 단일 API로 제공한다. 스테이지별 뷰어(`view_semantic.py`, `view_instances.py`, `view_primitives.py` 등)는 이 코어를 컴포지션으로 재사용하여 **인터랙션 문법의 전 스테이지 일관성**을 보장한다.

### Data Format Standard

**내부 표준은 PCD binary_compressed**, **수용 입력은 XYZ·PCD**의 이중 계층으로 확정한다. `io/cloud_reader.py`가 입구에서 **PCD로 정규화**하는 **anti-corruption layer** 역할을 수행하며, 이후 모든 스테이지는 PCD만 취급하여 **`pcl::PointCloud<pcl::PointXYZRGBNormal>` 제로카피 역직렬화**의 이점을 최대화한다. 스테이지 간 비점군 산출물(인스턴스 레지스트리, 프리미티브 그래프)은 **Parquet** 또는 **GraphML**로 직렬화하여 컬럼형 메모리 매핑 로드를 활용한다.

## Component Design

### Repository Structure

```
cloud2bim_automator/
├── configs/                    # 스테이지 파라미터, 불변 제약
├── src/c2b/
│   ├── io/                    # 포맷 어댑터, artifact_store
│   ├── preprocess/            # 타일링, 다운샘플링, 정렬, 노이즈 제거
│   ├── segmentation/          # PTv3 추론, clutter 필터
│   ├── instancing/            # 인스턴스 분리, UUID 레지스트리
│   ├── primitives/            # RANSAC, 평면 병합, 경계, 개구부
│   ├── graph/                 # 프리미티브 그래프, 관계 추론
│   ├── reconstruction/        # PolyFit 러너, 폴백, 매시 검증
│   ├── usd/                   # USD Stage 빌더, Prim 스키마
│   ├── qa/                    # 토폴로지·기하 체커, PDF 리포트
│   ├── viz/                   # Open3D 시각화 레이어
│   └── pipeline/              # 오케스트레이터, CLI, viz_hooks
├── data/{raw,interim,snapshots,output}/
├── third_party/               # Pointcept, PolyFit 오프라인 고정
├── scripts/                   # 스파이크, 벤치마크, 환경 구축
├── tests/                     # pytest + hypothesis + snapshot
└── docs/                      # ARCHITECTURE, AGENTS, DATAFLOW
```

### Stage Contract Schema

`pipeline/stage_contracts.py`가 각 스테이지의 **입출력 타입·파일 경로 규약·필수 메타데이터**를 **Pydantic v2 모델**로 선언하여 단일 소스 오브 트루스 역할을 한다. 이 계약은 `tests/test_viz_coverage.py`가 **스테이지 추가 시 대응 뷰어 존재 여부를 자동 검증**하는 기반이며, Claude Code/Cursor 에이전트가 스테이지 단위로 독립 구현할 때 **인터페이스 규약 위반을 컴파일 타임에 포착**하는 방어선이 된다.

## USD Prim Schema

USD Stage는 **계층적 Xform 구조** 위에 각 인스턴스를 Mesh Prim으로 배치한다. 최상위는 **`/World/Cloud2BIM/<ScanID>`** 루트이며, 그 하위에 **`Structure`**(벽·바닥·천장·기둥) · **`Openings`**(문·창) · **`Clutter`**(분리 보관된 가구·인체 인스턴스) 세 개의 Scope가 존재한다. 각 Mesh Prim은 **`c2b:instance_uuid`**(string, PTv3 추론 직후 발급된 UUID4), **`c2b:semantic_class`**(token, ScanNet 40 클래스 또는 축약 taxonomy), **`c2b:confidence`**(float, PTv3 로짓 최대값 정규화), **`c2b:source_stage`**(token, 산출 스테이지 식별자)를 보유한다. 이 스키마는 서이의 **통합·관리 시스템**이 **USD 질의만으로 스테이지 출처를 역추적**할 수 있게 하며, 승재의 **객체 트래킹 모듈**이 Clutter Scope를 **추적 후보 앵커**로 직접 소비할 수 있는 데이터 계약을 제공한다.

## Development Workflow

### AI-Assisted Development Strategy

Amiee의 개입은 **3계층 모델**로 관리된다. **최상층**은 아키텍처·계약 결정(`stage_contracts.py`, `configs/*.yaml` 기본값, USD Prim 스키마, PCD 채널 구성)으로 Amiee가 직접 확정하여 에이전트에게 **불변 제약**으로 전달한다. **중간층**은 외부 라이브러리 경계면 코드(PTv3 추론 래퍼, PolyFit 바이너리 호출, USD 직렬화)로 에이전트가 초안을 작성하되 Amiee가 **머지 전 리뷰**하여 **잘못된 라이브러리 가정의 누적**을 차단한다. **최하층**은 보일러플레이트·유틸리티·테스트 픽스처로 에이전트에게 **완전 위임**하며 최종 머지 커밋만 확인한다. 이 정책은 `AGENTS.md`에 **리뷰 트리거 규칙**으로 명시되어 에이전트가 파일 경로만으로 PR 리뷰 요청 여부를 자동 판단한다.

| Phase | Primary Tool | Purpose |
|-------|------|---------|
| 아키텍처 스파이크 | Claude (web) | 알고리즘 설계, 대안 비교 |
| 계약 정의 | Claude Code | `stage_contracts.py`, Pydantic 모델 |
| 스테이지 구현 | Cursor | 개별 스테이지 코드, 단위 테스트 |
| 디버깅 | Claude Code | 세션 메모리 활용, 트레이스 분석 |
| 시각화 뷰어 | Cursor | `viz/stages/*.py` 반복 생성 |
| 문서화 | Claude (web) | AGENTS.md, ARCHITECTURE.md 업데이트 |

### Git Strategy

**Trunk-based development with short-lived feature branches**를 채택한다. GitFlow의 `develop`/`release` 브랜치는 1인 주도 프로젝트에 과잉 구조이며, 스테이지 단위 PR이 **평균 2~3일 내 머지**되는 에이전트 주도 워크플로와 자연스럽게 맞물린다. 브랜치 네이밍은 `stage/<name>`, `fix/<issue>`, `chore/<task>`로 단순화한다.

### Package and Environment Management

**uv**(Rust 기반 Python 패키지 매니저)를 순수 Python 의존성의 기본 도구로 채택하며, **PCL·CGAL·PolyFit 같은 네이티브 의존성은 conda-forge 환경**에서 별도 관리하는 **하이브리드 전략**을 쓴다. `environment.yml`이 conda 레이어를, `pyproject.toml`이 uv 레이어를 정의하며, `scripts/setup_wsl.sh`가 양 환경을 순차 구축한다. 이 분리는 **uv의 초고속 의존성 해석 이점**과 **conda-forge의 네이티브 바이너리 안정성**을 동시에 확보한다.

### Testing Strategy

**pytest + hypothesis + pytest-snapshot**의 3층 구조를 채택한다. **pytest**가 단위·통합 테스트의 표준 프레임워크 역할을 하고, **hypothesis**가 **기하 불변식**(평면 병합의 교환법칙, 중력 정렬 후 Z축 법선 일치, UUID 보존의 전사성)을 **속성 기반 테스트**로 검증한다. **pytest-snapshot**은 Open3D 뷰어의 오프스크린 렌더 PNG를 **시각적 회귀 테스트**로 고정하여 `viz/` 레이어의 의도치 않은 변경을 포착한다. 테스트 커버리지 목표는 **코어 스테이지 로직 80%, 외부 라이브러리 래퍼 60%, 시각화 레이어 스모크 테스트 수준**이다.

### CI/CD Pipeline

오프라인 운용 제약을 반영하여 **GitHub Actions 호스티드 러너 대신 로컬 pre-commit 훅 + 수동 릴리즈 태깅**을 채택한다. 코드는 GitHub private repo에 동기화되지만 CI 실행은 **WSL2 내부의 `pre-commit` 프레임워크**가 담당하며, `ruff format/lint`, `mypy --strict`, `pytest tests/unit`, `pytest tests/viz --snapshot-update` 순으로 실행된다. 릴리즈는 `scripts/release.sh`가 **semver 태깅 + `third_party/` 무결성 체크섬 검증 + 오프라인 의존성 스냅샷**을 원자적으로 수행한다.

## Risk Mitigation via Week-1 Spikes

8주 타임라인의 1주차 전체를 **세 리스크 영역의 병렬 검증**에 배정한다. **PTv3 일반화 스파이크**(`scripts/ptv3_sanity_check.py`)는 MEDISC 연구실 단일 방의 XYZ/PCD를 ScanNet 사전학습 PTv3에 투입하여 **의미 라벨 품질을 Open3D 뷰어로 육안 검수**한다. 연구실 환경은 S3DIS·ScanNet 분포에 근접하므로 **zero-shot 실용 성능을 기대**하되, 실패 시 **소규모 파인튜닝 경로**(연구실 스캔 5~10건 수동 라벨링)로 분기한다. **PolyFit 폴백 스파이크**는 PolyFit 바이너리의 WSL2 빌드 성공 여부와 **단일 방 규모 평면 집합에서 BILP solver 실행 시간**을 실측하며, 10분을 초과하면 폴백 경로를 Must-have로 승격한다. **USD smoke test**(`scripts/usd_smoke_test.py`)는 10개 Mesh Prim을 가진 toy Stage를 생성·역직렬화하여 **custom attribute 왕복 보존**을 1일 내 검증한다. 세 스파이크의 결과는 2주차 본 구현 착수 전 **설계 조정의 경험적 근거**로 작동한다.

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| PTv3 연구실 일반화 실패 | Low-Medium | High | Week-1 스파이크, 파인튜닝 폴백 경로 |
| PolyFit BILP 확장성 | Medium | Medium | Alpha-shape 폴백을 코어에 내장 |
| USD UUID 보존 구현 | Low | High | Week-1 smoke test, custom attribute 왕복 검증 |
| 6GB VRAM 초과 | Medium | High | voxel 5cm + FP16 + tile 40k 상한 고정 |
| WSL2 빌드 마찰 | Medium | Medium | conda-forge 바이너리 우선, 소스 빌드 회피 |
| GPU thermal throttling | Medium | Low-Medium | `run_offline.sh`에 온도 모니터링 + 쿨다운 |

## Success Metrics

**정량 게이트**는 **벽면 체적 IoU ≥ 0.75**, **Hausdorff 거리 95 백분위수 ≤ 50mm**, **슬래브 법선 편차 RMS ≤ 2°**, **clutter 제거 recall ≥ 0.90 / precision ≥ 0.85**, **최종 매시 2-manifold 비율 ≥ 0.95**, **자가교차 면 비율 ≤ 1%**, **USD 인스턴스 UUID 보존율 100%**로 구성되며 `qa/` 스테이지가 자동 판정한다. MEDISC 연구실은 **재접근·재측정이 자유로운** 환경이므로 정량 지표의 **실측 baseline을 파일럿 단계에서 직접 수립**할 수 있으며, 이는 병원 환경 대비 본 MVP의 결정적 이점이다. **정성 게이트**는 **Prof. Gong Hyun-jung 검수 통과**와 **디지털트윈 팀 내부 사용성 피드백**(나현의 "수동 보정 시간 50% 이상 단축" 기준)이다. **E2E 처리 시간 상한**은 **단일 방(약 10m×10m, 500만~1000만 포인트) 기준 60초**이며, 전체 연구실 층 규모는 **백그라운드 배치 모드**로 분리하여 상한 제약에서 제외한다.

## Cost Analysis

MVP의 실질 비용은 **Claude Code 및 Cursor 구독(월 $40 내외)**에 한정된다. 하드웨어는 기존 RTX 3060 Laptop을 재사용하며, 모든 소프트웨어 스택(Pointcept, PCL, PolyFit, CGAL, IfcOpenShell, usd-core, Open3D)은 오픈소스이고 외부 API 호출이 전무하므로 **클라우드 비용·데이터 전송료·라이선스 비용이 0**이다. 이는 앞선 JKJ-AAPP의 zero-budget 아키텍처 철학과 일관되며, MEDISC의 연구 예산 제약 하에서 **장기 운용 가능성**을 보장한다.

| Item | Monthly Cost | Notes |
|------|-------------|-------|
| Claude Code | $20 | 세션 메모리 기반 디버깅 |
| Cursor | $20 | AGENTS.md 규칙 기반 스테이지 구현 |
| Hardware | $0 | 기존 RTX 3060 Laptop |
| Software stack | $0 | 전면 오픈소스 |
| External APIs | $0 | 완전 오프라인 운용 |
| **Total** | **$40** | |

## Timeline (8-Week MVP)

**Week 1**은 세 영역 병렬 스파이크와 WSL2 이중 런타임 환경 구축에 전담되며, 이 단계의 산출물은 **설계 조정 메모와 리스크 재평가 보고서**다. **Week 2~3**은 `io/`·`preprocess/`·`segmentation/` 스테이지 구현과 `view_semantic.py`·`view_clutter_mask.py`까지의 **첫 end-to-end 가시화**를 목표로 하며, "연구실 단일 방 스캔이 Open3D에서 의미 분할된 채로 보인다"는 **중간 마일스톤**이 이 시점에 달성된다. **Week 4~5**는 `instancing/`·`primitives/`·`reconstruction/` 스테이지와 폴백 기반 **첫 매시 산출**을 완료한다. **Week 6**은 `usd/` Stage 직렬화와 UUID·의미 속성 보존을 마무리하여 "단일 방이 USD로 나온다"는 **MVP 기능 완료 지점**에 도달한다. **Week 7**은 `qa/` 스테이지와 정량 게이트 자동화를, **Week 8**은 연구실 전체 층 실측·Prof. Gong 검수·디지털트윈 팀 통합 리뷰를 수행한다. PolyFit BILP 최적화, IFC 출력, GNN refiner, DXF prior는 **Phase 2 백로그**로 명시적으로 이관된다.

## Documentation Requirements

- `docs/ARCHITECTURE.md` — 스테이지 DAG, 데이터 흐름, 런타임 토폴로지
- `docs/AGENTS.md` — Claude Code/Cursor 에이전트의 리뷰 트리거 규칙, 3계층 개입 모델
- `docs/DATAFLOW.md` — 파일 경로 규약, `stage_contracts.py` 매핑
- `docs/USD_SCHEMA.md` — Prim 계층·custom attribute·서이 모듈 연동 계약
- `docs/CLUTTER_HANDOFF.md` — 승재 모듈과의 `data/semantic/clutter/` 인터페이스
- `docs/OFFLINE_OPERATIONS.md` — WSL2 셋업, 의존성 스냅샷, 릴리즈 절차
- `docs/QA_METRICS.md` — 정량 게이트 정의와 측정 방법론

---

**Version:** 1.0
**Last Updated:** 2026-04-09
**Next Review:** Week-1 스파이크 완료 후 (2026-04-16 예정)
**Technical Lead:** Amiee
**Pilot Environment:** MEDISC 연구실
