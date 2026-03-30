# D:\API — Softhills 3D Visualization SDK Reference Index

> 최종 갱신: 2026-02-17
> 용도: Claude Code 세션에서 플러그인 개발 시 참조 문서 모음

---

## 제품 비교

| 제품 | DLL | 유형 | 진입점 | 비고 |
|------|-----|------|--------|------|
| **VIZCore3DX.Core** | 20MB | Low-level 엔진 | `new VIZCore3DX.Core()` | 현재 DefaultFilterPlugin이 사용 |
| **VIZCore3DX.NET** | 30MB | 신버전 WinForms 래퍼 | `VIZCore3DXControl` (UserControl) | Manager 기반 API |
| **VIZCore3D.NET** | 294MB | 레거시 WinForms 래퍼 | `VIZCore3DControl` (UserControl) | 가장 풍부한 API, Aspose.Cells 번들 |
| **PluginConnector** | — | 플러그인 계약 | `IEntryConnector` + `IPluginService` | 호스트(VIZZARDX)와 플러그인 연결 |

---

## 문서 목록

### 1. API 레퍼런스 (리플렉션 기반)

| 파일 | 크기 | 내용 |
|------|------|------|
| `VIZCore3DX.Core-API.md` | 16K / 312줄 | 204개 공개 타입, 5개 네임스페이스. Core, View, Node, Scene, Camera, QueryCondition 등 |
| `VIZCore3DX.NET-API.md` | 51K / 1,623줄 | 373개 공개 타입, 6개 네임스페이스. VIZCore3DXControl, Manager, Data, Event 등 |
| `VIZCore3D.NET-API.md` | 33K / 471줄 | 638개 공개 타입 (VIZCore3D.NET만), 13개 네임스페이스. 가장 방대한 API |
| `PluginConnector-API.md` | 12K / 369줄 | 7개 타입. IEntryConnector, IPluginService, PluginVO + 라이프사이클 다이어그램 |

### 2. 온라인 문서 (웹 크롤링)

| 파일 | 크기 | 내용 |
|------|------|------|
| `VIZCore3DX.Core-WebDocs.md` | 33K / 926줄 | 공식 문서 24개 페이지 — 141 API 타입 (80 클래스, 16 구조체, 41 열거형). 한국어 설명, 파라미터 의미, 상속 계층 |
| `VIZCore3D.NET-WebDocs.md` | 26K / 776줄 | 공식 문서 25개 핵심 클래스 — ~300 타입. 메서드별 파라미터 의미 포함 |
| `VIZCore3D.NET-XMLdocs.md` | 16K / 388줄 | VIZCore3D.NET.xml(9,390 멤버)에서 핵심 API 설명 추출 보강 문서 |

### 3. GitHub 예제 (전체 소스코드)

| 파일 | 크기 | 내용 |
|------|------|------|
| `VIZCore3DX.NET-Examples.md` | 191K / 5,221줄 | **14개 프로젝트** 전체 소스. Demo, Search, SearchSpace, Clash, Section, Camera, Snapshot, Recording, Frame, CustomModelTree 등 |
| `VIZCore3D.NET-Examples.md` | 597K / 14,523줄 | **22개 프로젝트** 전체 소스 (110+ 중 선별). Demo, Search, Filter, UDA, Selection, Clash, Note, Section, Camera, Model, Drawing, Export, Animation |

### 4. 실전 레시피 & 템플릿

| 파일 | 크기 | 내용 |
|------|------|------|
| `COOKBOOK.md` | 18K / 649줄 | 13개 레시피: 플러그인 구조, 리본 메뉴, DockPanel, 모델 열기/닫기, 카메라, 노드 검색, 색상, 표시/숨김, 이벤트, INI, Plugin.xml, 스켈레톤 |
| `TEMPLATE_VIZCore3DX.Core.md` | 1K | CLAUDE.md 참조 템플릿 (Core 엔진 프로젝트용) |
| `TEMPLATE_VIZCore3DX.NET.md` | 1K | CLAUDE.md 참조 템플릿 (신버전 래퍼 프로젝트용) |
| `TEMPLATE_VIZCore3D.NET.md` | 1K | CLAUDE.md 참조 템플릿 (레거시 래퍼 프로젝트용) |

### 5. 유틸리티 (스크립트)

| 파일 | 용도 |
|------|------|
| `extract_xmldoc.ps1` | VIZCore3D.NET.xml에서 멤버 설명 추출하는 PowerShell 스크립트 |
| `inspect_pluginconnector.ps1` | PluginConnector.dll 리플렉션 분석 스크립트 |

---

## 핵심 API 패턴 요약

### VIZCore3DX.Core (DefaultFilterPlugin이 사용하는 엔진)

```
Core core = new VIZCore3DX.Core();
core.View.Initialize(handle);        // 뷰 초기화
core.View.Open(filePath);            // 모델 열기
core.View.SetNodeFilter(nodes);      // 노드 필터 설정
core.View.ResetNodeFilter();          // 필터 해제
core.Scene.GetNodes();               // 전체 노드
core.Scene.Query(condition);         // 조건 검색
```

### VIZCore3DX.NET (WinForms 컨트롤 래퍼)

```
vizcore3dxControl.Object3D.Find.QuickSearch(keyword);  // 키워드 검색
vizcore3dxControl.Object3D.Show(nodes, show);          // 표시/숨김
vizcore3dxControl.Object3D.Select(nodes);              // 선택
vizcore3dxControl.Object3D.Color.SetColor(nodes, c);   // 색상 변경
vizcore3dxControl.Object3D.FromFilter(filter);         // 필터 조건 검색
vizcore3dxControl.View.XRay.Enable(flag);              // X-Ray 모드
vizcore3dxControl.View.BeginUpdate();                  // 렌더링 일시정지
vizcore3dxControl.View.EndUpdate();                    // 렌더링 재개
```

### VIZCore3D.NET (레거시 래퍼)

```
vizcore3d.Object3D.Find.QuickSearch(keyword, true, true);  // 검색
vizcore3d.Object3D.LockedHidden.Lock(nodes, true);        // 잠금
vizcore3d.Object3D.Group.SetNameFilter(names);            // 그룹 필터
vizcore3d.Object3D.UDA.GetValues(nodes, key);             // UDA 값 조회
vizcore3d.Object3D.GeometryProperty.FromFilter(nodes);    // 지오메트리 필터
vizcore3d.View.MiniView.Enable = true;                    // 미니뷰
vizcore3d.Model.Comparison.Compare(a, b);                 // 모델 비교
```

### 플러그인 라이프사이클 (PluginConnector)

```
[호스트 시작] → LoadPlugins() → new Plugin(IPluginService)
    → OnInitializedAppEvent    (앱 초기화 완료)
    → OnModelOpenedEvent       (모델 열기)
    → OnModelClosedEvent       (모델 닫기)
```

---

## 예제 프로젝트 목록

### VIZCore3DX.NET (14개)

| # | 프로젝트 | 주요 기능 |
|---|----------|----------|
| 1 | Demo | 종합 데모 — 모델, 객체, 섹션, 뷰, UDA, 노트 |
| 2 | Search | QuickSearch 키워드 기반 노드 필터링 |
| 3 | SearchSpace | FromZone 공간 바운딩 박스 검색 |
| 4 | SelectByBox_IncludeAssembly | 박스 선택 + 상위 어셈블리 포함 |
| 5 | Clash | 간섭 체크 (두 그룹 간) |
| 6 | ClashTest_MoveTest | 이동 경로 간섭 체크 |
| 7 | SectionBoxControl | 섹션 박스 생성/리사이즈/오프셋 |
| 8 | SectionBoxSize | 트랙바로 섹션 박스 크기 조절 |
| 9 | CameraDataSaver | 카메라 데이터 저장/로드/전환 |
| 10 | Snapshot | 스냅샷 생성/복원/JSON 내보내기 |
| 11 | Recording | ffmpeg 화면 녹화 |
| 12 | Frame | 프레임/격자선 관리 |
| 13 | VIZXtoVIZ | VIZX → VIZ 변환 |
| 14 | CustomModelTree | 커스텀 TreeView 지연 로딩 + 가시성 동기화 |

### VIZCore3D.NET (22개 선별)

| # | 프로젝트 | 카테고리 | 주요 기능 |
|---|----------|----------|----------|
| 1 | Demo | Core | 종합 데모 |
| 2 | Search | Core | 키워드/타입 검색 |
| 3 | Group | Filter | 그룹 필터 |
| 4 | LockedHidden | Filter | 잠금/숨김 관리 |
| 5 | Structure | Filter | 구조 필터 |
| 6 | UDA | UDA | 사용자 정의 속성 |
| 7 | UDAGrouping | UDA | UDA 기반 그루핑 |
| 8 | SelectionBox | Selection | 박스 선택 |
| 9 | SpaceSearch | Selection | 공간 검색 |
| 10 | ZoneObjects | Selection | 구역 객체 |
| 11 | ClashTest | Clash | 간섭 검사 |
| 12 | Note | Notes | 3D 노트 |
| 13 | SectionBoxSize | Section | 섹션 박스 |
| 14 | CameraControl | Camera | 카메라 제어 |
| 15 | MiniView | Camera | 미니뷰 |
| 16 | ModelComparison | Model | 모델 비교 |
| 17 | GeometryProperty | Model | 지오메트리 속성 |
| 18 | Material | Model | 재질 |
| 19 | ShapeDrawing | Drawing | 도형 그리기 |
| 20 | CaptureImage | Export | 이미지 캡처 |
| 21 | Snapshot | Export | 스냅샷 |
| 22 | Animation.Objects | Animation | 객체 애니메이션 |

---

## CLAUDE.md 에서 참조하는 법

프로젝트의 CLAUDE.md에 아래처럼 추가하면 Claude Code가 자동으로 참조합니다:

```markdown
## Shared API Reference

- 전체 문서 인덱스: `D:\API\INDEX.md` 참조
- VIZCore3DX.Core.dll API: `D:\API\VIZCore3DX.Core-API.md`
- 실전 코드 레시피: `D:\API\COOKBOOK.md`
- GitHub 예제: `D:\API\VIZCore3DX.NET-Examples.md`
```

또는 DLL별 템플릿을 사용:
- `TEMPLATE_VIZCore3DX.Core.md` — Core 엔진 프로젝트용
- `TEMPLATE_VIZCore3DX.NET.md` — 신버전 래퍼 프로젝트용
- `TEMPLATE_VIZCore3D.NET.md` — 레거시 래퍼 프로젝트용

---

## 갱신 이력

| 날짜 | 내용 |
|------|------|
| 2026-02-17 | 초기 생성 — 리플렉션 API 문서 4종, 온라인 문서 3종, GitHub 예제 2종, COOKBOOK, 템플릿 3종 |
