# VIZWide3D V3.0.26.205 API Reference

> **제품**: VIZWide3D - 웹 기반 3D Visualization 컴포넌트
> **제조사**: SOFTHILLS
> **기술 스택**: JavaScript (ES Module) + WebAssembly (`.wasm`)
> **버전**: V3.0.26.205

---

## 목차

1. [개요](#1-개요)
2. [파일 구조](#2-파일-구조)
3. [초기화](#3-초기화)
4. [Configuration (설정)](#4-configuration-설정)
5. [Model (모델 파일 관리)](#5-model-모델-파일-관리)
6. [View (뷰 제어)](#6-view-뷰-제어)
7. [Object3D (3D 객체 관리)](#7-object3d-3d-객체-관리)
8. [Selection (선택)](#8-selection-선택)
9. [Review (리뷰/마크업)](#9-review-리뷰마크업)
10. [Note (노트/주석)](#10-note-노트주석)
11. [Measure (측정)](#11-measure-측정)
12. [Section (단면)](#12-section-단면)
13. [DrawingMarkup (2D 드로잉 마크업)](#13-drawingmarkup-2d-드로잉-마크업)
14. [Snapshot (스냅샷)](#14-snapshot-스냅샷)
15. [ShapeDrawing (형상 드로잉)](#15-shapedrawing-형상-드로잉)
16. [Markup3D (3D 마크업)](#16-markup3d-3d-마크업)
17. [Walkthrough (워크스루)](#17-walkthrough-워크스루)
18. [Fly (비행 모드)](#18-fly-비행-모드)
19. [Frame (프레임)](#19-frame-프레임)
20. [ViewCube (뷰큐브)](#20-viewcube-뷰큐브)
21. [MiniMap (미니맵)](#21-minimap-미니맵)
22. [Texture (텍스처)](#22-texture-텍스처)
23. [Event Handlers (이벤트 핸들러)](#23-event-handlers-이벤트-핸들러)
24. [Enum (열거형 상수)](#24-enum-열거형-상수)

---

## 1. 개요

VIZWide3D는 웹 브라우저에서 대용량 3D CAD 모델을 시각화하기 위한 JavaScript/WebAssembly 기반 컴포넌트입니다. ES Module로 제공되며, `VIZCore3DModule` 클래스를 통해 인스턴스를 생성하고 API에 접근합니다.

### 핵심 아키텍처

```
VIZCore3DModule (vizcore)
├── Configuration      # 초기 설정
├── Model              # 모델 파일 로드/관리
├── View               # 카메라, 렌더링, 배경 등 뷰 제어
├── Object3D           # 3D 객체 선택/표시/색상/변환
│   ├── Node           # 노드 트리 탐색
│   ├── NodeInfo       # 노드 정보 조회
│   ├── NodeTransform  # 노드 변환(이동/회전)
│   ├── Color          # 객체 색상 제어
│   ├── Transform      # 변환 핸들
│   └── UDA            # 사용자 정의 속성(User Defined Attribute)
├── Selection          # 선택 단위/레벨 설정
├── Review             # 리뷰 아이템 관리
├── Note               # 2D/3D/Surface 노트
├── Measure            # 거리/각도/좌표 측정
├── Section            # 단면 절단
├── DrawingMarkup      # 2D 드로잉 마크업
├── Snapshot           # 화면 캡처
├── ShapeDrawing       # 3D 형상 드로잉 (Box, Cylinder, Sphere 등)
├── Markup3D           # 3D 마크업
├── Walkthrough        # 1인칭 워크스루
├── Fly                # 비행 모드
├── Frame              # 프레임 표시
├── ViewCube           # 뷰큐브 표시/제어
├── MiniMap            # 미니맵
├── Texture            # 텍스처 관리
├── Enum               # 열거형 상수
└── EventHandler       # 이벤트 등록/해제
```

### V2.1 대비 주요 변경사항

#### 아키텍처 변경

| 항목 | V2.1.26.128 | V3.0.26.205 |
|------|-------------|-------------|
| **파일 구성** | 개별 JS 소스 파일 (~80개) | 단일 webpack 번들 (`VIZCore3D.js`) |
| **jQuery 의존** | 있음 (`jquery-3.2.1.js`) | 없음 (순수 JS) |
| **WebAssembly** | 단일 (`shdcore.wasm`) | 3분할 (`wVIZCore3D.wasm`, `wLoader.wasm`, `wVIZCoreUtil.wasm`) |
| **CSS** | 외부 CSS (`VIZCore.css`) | 내장 |
| **클래스 이름** | `VIZ3DCore` / `VIZCore` | `VIZCore3DModule` |

#### API 시그니처 변경

| 기능 | V2.1 | V3.0 |
|------|------|------|
| **모듈 import** | `import VIZ3DCore from "./VIZCore3D/VIZCore.js"` | `import VIZCore3DModule from "./VIZCore3D/VIZCore3D.js"` |
| **모델 열기** | `vizcore.Model.OpenHeader(url, key, onload)` | `vizcore.Model.OpenFile(key, url, onload, onerror)` (파라미터 순서 변경) |
| **경로 설정** | `Configuration.Default.WebAssembly.Path = "...shdcore.wasm"` | `Configuration.Default.ResourcePath = "./VIZCore3D/resource/"` |
| **RENDER_MODES 값** | 문자열 (`'Smooth'`, `'Xray'`) | 숫자 (`0`, `1`) |
| **PROJECTION_MODES** | `Orthographic:0, Perspective:1` | `Perspective:0, Orthographic:1` (순서 반전) |
| **단면 모드** | `CLIPPING_MODES` (문자열: `'X'`, `'Y'`, `'Z'`, `'Box'`) | `SectionType` (숫자: `XPlus:0` ~ `OutBox:7`, ±방향 구분) |
| **이벤트 등록** | `On~Event(callback)` 메서드 방식 | `On~` 프로퍼티 할당 + `EventHandler.addEventListener` |
| **EVENT_TYPES** | 계층 객체 (`{View:{Init:'View.Init'}}`) | 플랫 숫자 (`{Model_LoadProgress:1}`) |
| **선택 설정** | `View.SetSelectionUnit(unit)` | `Selection.Unit = unit` (프로퍼티 방식) |

#### V3.0 신규 기능

| 기능 | 설명 |
|------|------|
| **MiniMap** | 미니맵 패널 생성/표시 |
| **Markup3D** | 3D 공간 마크업 |
| **Texture** | 텍스처 관리 모듈 |
| **UI_TYPE.RIBBONBAR_SIMPLE** | 간소화 리본바 UI 타입 추가 |
| **Model.AddFile** | 배열 방식 복수 파일 추가 지원 |
| **Model.GetOpenFiles** | 열린 파일 키 목록 반환 |
| **View.SetPivotGuideLineVisible/Alpha/Thickness** | 피벗 가이드라인 세부 제어 |
| **View.BeginBackgroundRendering/EndBackgroundRendering** | 백그라운드 렌더링 |
| **Object3D.Node** | 노드 트리 탐색 전용 하위 모듈 분리 |
| **SectionType ±방향** | X/Y/Z 각 축의 Plus/Minus 방향 구분 지원 |
| **RENDER_MODES 확장** | Transparent, Hidden 모드 추가 |
| **ControlModeKind** | MINIMAP, DRAWING 등 세분화된 제어 모드 |
| **CameraControlModeKind** | FreeRotate, PivotRotate 등 카메라 제어 모드 열거형 추가 |
| **SelectionObject3DTypes 확장** | TRANSPARENT_OBJECT, CHANGE_COLOR_OBJECT 추가 |

#### V2.1 전용 기능 (V3.0에 미포함)

| 기능 | 설명 |
|------|------|
| **Animation** | 타임라인 기반 애니메이션 재생/제어 |
| **Disassembly** | 어셈블리 분해 (그룹별/선택/전체) |
| **Group** | 객체 그룹 생성/관리/효과 |
| **AnalysisResult** | Abaqus INP/RPT 해석 결과 시각화 |
| **View.Weather** | 날씨 효과 (비/눈/구름/안개) |
| **View.Sky** | 스카이박스 |
| **View.MultiCamera** | 멀티 카메라 뷰 |
| **Object3D.Material** | 재질(PBR) 생성/텍스처/셰이더 제어 |
| **Object3D.GeometryProperty** | 기하 속성 조회 |
| **GeometryUtility (Osnap)** | 스냅 포인트 표시 |
| **CLIPPING_MODES.SELECTBOX** | 선택 박스 단면 모드 |
| **View.GetCurrentImage** | 현재 화면 Base64 캡처 |
| **Section.ShowLine / ChangeLineColor** | 단면 라인 표시/색상 |
| **MEASURE_UNIT / ACCUMULATION_UNIT** | 측정 단위 열거형 |
| **ANIMATION_PLAY_MODE** | 애니메이션 재생 모드 |
| **DOWNLOAD_API** | 다운로드 API 선택 (Fetch/XHR/jQuery) |

#### 마이그레이션 참고 (V2 → V3)

```javascript
// ── V2.1 ──
import VIZ3DCore from "./VIZCore3D/VIZCore.js";
import { VIZCore } from "./VIZCore3D/VIZCore.js";
let vizcore = new VIZ3DCore(view);

vizcore.Configuration.Default.Path = "./VIZCore3D/";
vizcore.Configuration.Default.WebAssembly.Path = "./VIZCore3D/lib/shdcore/shdcore.wasm";

vizcore.Model.OpenHeader("model/sample_wh.vizw", "sample", onload);
vizcore.View.SetRenderMode(VIZCore.Enum.RENDER_MODES.Smooth);       // 문자열 'Smooth'
vizcore.View.SetProjection(VIZCore.Enum.PROJECTION_MODES.Perspective); // 값 = 1
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.Z);               // 문자열 'Z'
vizcore.View.SetSelectionUnit(VIZCore.Enum.SELECT_UNIT.Part);

// ── V3.0 ──
import VIZCore3DModule from "./VIZCore3D/VIZCore3D.js";
const vizcore = new VIZCore3DModule(view);

vizcore.Configuration.Default.Path = "./VIZCore3D/vizcore/";
vizcore.Configuration.Default.ResourcePath = "./VIZCore3D/resource/";

vizcore.Model.OpenFile("sample", "./model/sample.vizw", onload, onerror); // key, url 순서 변경
vizcore.View.SetRenderMode(vizcore.Enum.RENDER_MODES.Smooth);        // 숫자 0
vizcore.View.SetProjection(vizcore.Enum.PROJECTION_MODES.Perspective); // 값 = 0
vizcore.Section.Create(vizcore.Enum.SectionType.ZPlus);                // 숫자 4
vizcore.Selection.Unit = vizcore.Enum.SELECT_UNIT.Part;
```

---

## 2. 파일 구조

```
VIZWide3D V3.0.26.205/
├── index.html                          # 샘플 HTML (진입점)
├── favicon.ico
├── web.config
└── VIZCore3D/
    ├── VIZCore3D.js                    # 메인 JS 모듈 (ES Module, webpack 번들)
    └── resource/
        ├── wVIZCore3D*.wasm            # 3D 렌더링 엔진 (WebAssembly)
        ├── wLoader*.wasm               # 모델 로더 (WebAssembly)
        ├── wVIZCoreUtil*.wasm          # 유틸리티 (WebAssembly)
        ├── gulim_full*.json            # 글꼴 데이터
        ├── gulim_full_02*.png          # 글꼴 텍스처
        ├── env_map*.jpg                # 환경맵 이미지
        ├── MAN_texture*.jpg            # 아바타 텍스처
        ├── Man_Idle_Texture1_body*.dat # 아바타 Idle 애니메이션
        ├── Man_Run_Texture1_ani*.dat   # 아바타 Run 애니메이션
        ├── Man_Walk_Texture1_ani*.dat  # 아바타 Walk 애니메이션
        └── pressure_texture*.jpg       # 압력 텍스처
```

---

## 3. 초기화

### 기본 사용법

```javascript
import VIZCore3DModule from "./VIZCore3D/VIZCore3D.js";

// 뷰 컨테이너 생성
const container = document.createElement('div');
document.body.appendChild(container);

// 인스턴스 생성
const vizcore = new VIZCore3DModule(container);

// 초기화 파라미터
const param = {
    event: {
        onConfiguration: () => {
            // 초기화 전 설정 변경
            vizcore.Configuration.Default.Path = "./VIZCore3D/vizcore/";
            vizcore.Configuration.Default.ResourcePath = "./VIZCore3D/resource/";
        },
        onInit: () => {
            // 초기화 완료 후 콜백
            console.log("VIZCore3D Initialized!");
            vizcore.Model.OpenFile("key", "./model/sample.vizw", onload);
        }
    }
};

vizcore.Init(param);
```

### Init 파라미터 구조

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| `param.event.onConfiguration` | `Function` | 초기 환경 설정 콜백 (Init 내부에서 Configuration 생성 직후 호출) |
| `param.event.onInit` | `Function` | 초기화 완료 이벤트 콜백 |

---

## 4. Configuration (설정)

초기화 시 `onConfiguration` 콜백 내에서 설정합니다.

### Configuration.Default

| 속성 | 타입 | 설명 |
|------|------|------|
| `Path` | `string` | VIZCore 엔진 경로 |
| `ResourcePath` | `string` | 리소스 파일 경로 |
| `File` | `object` | 파일 캐시 관련 설정 (`EnableCache`, `RequestParam`) |
| `WebAssembly` | `object` | WebAssembly 캐시 설정 (`EnableCache`, `RequestParam`) |

### Configuration

| 속성 | 타입 | 설명 |
|------|------|------|
| `Type` | `Enum.UI_TYPE` | UI 타입 설정 (RIBBONBAR, TOOLBAR 등) |
| `Language` | `Enum.LANGUAGE_KEY` | 언어 설정 |

---

## 5. Model (모델 파일 관리)

모델 파일 열기, 추가, 닫기 등 파일 관리 기능을 제공합니다.

### 메서드

| 메서드 | 시그니처 | 설명 |
|--------|---------|------|
| `OpenFile` | `(key, url, onload, onerror)` | 모델 파일 열기 (기존 모델 닫고 새로 로드) |
| `AddFile` | `(key, url, onload, onerror)` 또는 `(fileArray)` | 모델 파일 추가 로드 (기존 모델 유지) |
| `Close` | `(callback)` | 모든 모델 닫기 |
| `CloseFile` | `(key)` | 특정 파일 닫기 |
| `GetOpenFiles` | `()` → `string[]` | 현재 열린 파일 키 목록 반환 |
| `GetUseCache` | `()` → `boolean` | 캐시 사용 여부 조회 |
| `SetUseCache` | `(enable)` | 캐시 사용 여부 설정 |
| `GetTotalCacheSize` | `()` → `number` | 전체 캐시 크기 조회 |
| `SetTotalCacheSize` | `(size)` | 전체 캐시 크기 설정 |
| `GetUseRenderProgressive` | `()` → `boolean` | 프로그레시브 렌더링 사용 여부 |
| `SetUseRenderProgressive` | `(enable)` | 프로그레시브 렌더링 설정 |
| `GetRenderProgressiveCount` | `()` → `number` | 프로그레시브 렌더링 카운트 조회 |
| `SetRenderProgressiveCount` | `(count)` | 프로그레시브 렌더링 카운트 설정 |

### OpenFile 사용 예시

```javascript
// 단일 파일 열기
vizcore.Model.OpenFile("model1", "./model/sample.vizw",
    (e) => { console.log("로드 완료", e); },
    () => { console.log("로드 실패"); }
);

// 파일 추가 (배열 방식)
vizcore.Model.AddFile([
    { key: "file1", url: "./model/part1.vizw", onload: fn, onerror: fn },
    { key: "file2", url: "./model/part2.vizw", onload: fn, onerror: fn }
]);
```

---

## 6. View (뷰 제어)

카메라, 렌더링, 배경, 그림자, 투영 등 뷰 관련 제어 기능입니다.

### 카메라 제어

| 메서드 | 설명 |
|--------|------|
| `FitAll()` | 전체 모델이 화면에 맞도록 카메라 조정 |
| `ResetView()` | 뷰 초기 상태로 리셋 |
| `MoveCamera(direction)` | 지정 방향으로 카메라 이동 |
| `CameraZoomIn()` | 카메라 줌인 |
| `CameraZoomOut()` | 카메라 줌아웃 |
| `ZoomSelectedObject()` | 선택 객체에 줌 |
| `FocusObjectByNodeID(nodeId)` | 특정 노드에 카메라 포커스 |
| `SetProjection(mode)` | 투영 모드 설정 (Perspective / Orthographic) |
| `SetFocusView(enable)` | 포커스 뷰 설정 |
| `GetFocusView()` | 포커스 뷰 상태 조회 |
| `BackupCamera()` | 현재 카메라 상태 백업 |
| `RollbackCamera()` | 백업된 카메라 상태 복원 |
| `DeleteCameraBackupData()` | 카메라 백업 데이터 삭제 |
| `GetCameraMatrix()` | 카메라 행렬 반환 |

### 렌더링 제어

| 메서드 | 설명 |
|--------|------|
| `SetRenderMode(mode)` | 렌더 모드 설정 (Smooth, Xray, Plastic 등) |
| `UpdateRender()` | 렌더링 갱신 |
| `RefreshRender()` | 렌더 순서 갱신 후 렌더링 |
| `SetShowEdge(enable)` | 엣지 표시 설정 |
| `SetEdgeColor(color)` | 엣지 색상 설정 |
| `GetEdgeColor()` | 엣지 색상 조회 |
| `SetSelectedObjectEdgeColor(color)` | 선택 객체 엣지 색상 설정 |
| `GetSelectedObjectEdgeColor()` | 선택 객체 엣지 색상 조회 |
| `EnableShadow(enable)` | 그림자 활성화 |
| `SetSelectionXrayMode(enable)` | 선택 객체 X-ray 모드 설정 |
| `SetUseInitFitAll(enable)` | 초기 로드 시 FitAll 자동 실행 여부 |
| `BeginBackgroundRendering()` | 백그라운드 렌더링 시작 |
| `EndBackgroundRendering()` | 백그라운드 렌더링 종료 |

### 배경 제어

| 메서드 | 설명 |
|--------|------|
| `SetBackground(mode, color1, color2)` | 배경 모드 및 색상 설정 |
| `SetBackgroundColor(color1, color2)` | 배경 색상 설정 |
| `SetBackgroundMode(mode)` | 배경 모드 설정 |

### 피벗 (회전 중심)

| 메서드 | 설명 |
|--------|------|
| `SetPivotVisible(visible)` | 피벗 표시 여부 |
| `GetPivotVisible()` | 피벗 표시 상태 조회 |
| `SetPivotColor(color)` | 피벗 색상 설정 |
| `GetPivotColor()` | 피벗 색상 조회 |
| `SetPivotGuideLineVisible(visible)` | 피벗 가이드라인 표시 |
| `GetPivotGuideLineVisible()` | 피벗 가이드라인 표시 상태 |
| `SetPivotGuideLineAlpha(alpha)` | 피벗 가이드라인 투명도 |
| `GetPivotGuideLineAlpha()` | 피벗 가이드라인 투명도 조회 |
| `SetPivotGuideLineThickness(thickness)` | 피벗 가이드라인 두께 |
| `GetPivotGuideLineThickness()` | 피벗 가이드라인 두께 조회 |

### 뷰 방향 (프리셋)

| 메서드 | 설명 |
|--------|------|
| `ViewTopPlan()` | 상단 평면도 |
| `ViewBottomPlan()` | 하단 평면도 |
| `ViewFrontSection()` | 정면도 |
| `ViewBackSection()` | 배면도 |
| `ViewLeftElevation()` | 좌측면도 |
| `ViewRightElevation()` | 우측면도 |
| `ViewISOPlus()` | ISO+ 뷰 |
| `ViewISOMinus()` | ISO- 뷰 |
| `ViewISOLeftFrontTop()` | ISO 좌전상 |
| `ViewISORightFrontTop()` | ISO 우전상 |
| `ViewISOLeftBackTop()` | ISO 좌후상 |
| `ViewISORightBackTop()` | ISO 우후상 |
| `ViewISOLeftFrontBottom()` | ISO 좌전하 |
| `ViewISORightFrontBottom()` | ISO 우전하 |
| `ViewISOLeftBackBottom()` | ISO 좌후하 |
| `ViewISORightBackBottom()` | ISO 우후하 |
| `ViewFrontTopSide()` | 전면 상단 |
| `ViewFrontBottomSide()` | 전면 하단 |
| `ViewBackTopSide()` | 후면 상단 |
| `ViewBackBottomSide()` | 후면 하단 |
| `ViewLeftTopSide()` | 좌측 상단 |
| `ViewLeftBottomSide()` | 좌측 하단 |
| `ViewRightTopSide()` | 우측 상단 |
| `ViewRightBottomSide()` | 우측 하단 |
| `ViewLeftFrontSide()` | 좌전측 |
| `ViewLeftBackSide()` | 좌후측 |
| `ViewRightFrontSide()` | 우전측 |
| `ViewRightBackSide()` | 우후측 |

### 기타

| 메서드 | 설명 |
|--------|------|
| `RefreshSize()` | 뷰 크기 갱신 |
| `Resize()` | 리사이즈 처리 |

---

## 7. Object3D (3D 객체 관리)

3D 객체의 선택, 표시, 색상, 변환, 노드 탐색 등을 제어합니다.

### 선택 관련

| 메서드 | 설명 |
|--------|------|
| `Select(nodeIds)` | 노드 ID로 객체 선택 |
| `SelectAll()` | 전체 객체 선택 |
| `InvertSelection()` | 선택 반전 |
| `GetSelectedObject3D()` | 선택된 객체 정보 반환 |

### 표시 관련

| 메서드 | 설명 |
|--------|------|
| `Show(nodeIds, visible)` | 노드 표시/숨김 |
| `ShowAll()` | 전체 표시 |
| `ShowSelectedObject()` | 선택 객체만 표시 |
| `HideUnselectedObject()` | 미선택 객체 숨김 |

### 렌더 모드

| 메서드 | 설명 |
|--------|------|
| `SetEnableRenderMode(nodeIds, mode)` | 특정 객체 렌더 모드 설정 |
| `ClearRenderMode()` | 렌더 모드 초기화 |

### 정보 조회

| 메서드 | 설명 |
|--------|------|
| `GetBoundBox(nodeIds)` | 바운딩 박스 조회 |
| `GetBodyIds(nodeIds)` | Body ID 목록 조회 |
| `ExportNodeInfo(filter)` | 노드 정보 내보내기 |

### Object3D.Node (노드 트리 탐색)

| 메서드 | 설명 |
|--------|------|
| `GetRootNodeId()` | 루트 노드 ID |
| `GetNodeById(id)` | ID로 노드 조회 |
| `GetNodeID(name)` | 이름으로 노드 ID 조회 |
| `GetNodeIdByLevel(level)` | 레벨별 노드 ID 조회 |
| `GetChildId(nodeId)` | 자식 노드 ID 조회 |
| `GetParentId(nodeId)` | 부모 노드 ID 조회 |
| `GetFilterId(filter)` | 필터 조건으로 노드 ID 조회 |
| `GetInvertedId(nodeIds)` | 반전된 노드 ID 조회 |
| `GetInnerObjectsByBBox(bbox)` | 바운딩 박스 내 객체 조회 |
| `GetNodeItem(nodeId)` | 노드 아이템 조회 |
| `GetNodeLastIndex()` | 마지막 노드 인덱스 |
| `GetNodeMaxLevel()` | 최대 노드 레벨 |
| `GetNodeMaxNameLength()` | 최대 노드 이름 길이 |
| `GetNodeUntilLevel(level)` | 지정 레벨까지 노드 조회 |
| `SearchNodeIds(keyword)` | 키워드로 노드 검색 |

### Object3D.Color (객체 색상)

| 메서드 | 설명 |
|--------|------|
| `SetColor(nodeIds, color)` | 객체 색상 설정 |
| `GetColor(nodeIds)` | 객체 색상 조회 |
| `ClearColor(nodeIds)` | 색상 초기화 |
| `ClearAll()` | 전체 색상 초기화 |

### Object3D.Transform (변환 핸들)

| 메서드 | 설명 |
|--------|------|
| `GetTransform(nodeId)` | 변환 정보 조회 |
| `SetEnableHandle(enable)` | 변환 핸들 활성화 |
| `SetMoveRotate(nodeIds, matrix)` | 이동/회전 변환 적용 |
| `RestoreTransform(nodeIds)` | 변환 복원 |
| `RestoreTransformAll()` | 전체 변환 복원 |

### Object3D.UDA (사용자 정의 속성)

| 메서드 | 설명 |
|--------|------|
| `GetKeys(nodeId)` | UDA 키 목록 조회 |
| `GetValues(nodeId)` | UDA 값 목록 조회 |
| `FromNodeID(nodeId)` | 노드 ID로 UDA 조회 |
| `Select(key, value)` | UDA 키/값으로 객체 선택 |

---

## 8. Selection (선택)

선택 단위 및 레벨을 설정합니다.

| 속성/메서드 | 설명 |
|------------|------|
| `Unit` | 선택 단위 설정 (Body, Part, Assembly, Level) |
| `Level` | 선택 레벨 설정 |

---

## 9. Review (리뷰/마크업)

리뷰 아이템(측정, 노트, 마크업 등)의 생성, 조회, 편집, 삭제를 관리합니다.

| 메서드 | 설명 |
|--------|------|
| `GetAll()` | 전체 리뷰 아이템 조회 |
| `GetItem(id)` | 특정 리뷰 아이템 조회 |
| `SetItem(item)` | 리뷰 아이템 설정/수정 |
| `Select(id)` | 리뷰 아이템 선택 |
| `Delete(id)` | 리뷰 아이템 삭제 |
| `Show(id, visible)` | 리뷰 아이템 표시/숨김 |
| `EditTextEntity2D(id, text)` | 2D 텍스트 엔티티 편집 |
| `RestoreSnapShotReview(data)` | 스냅샷 리뷰 복원 |

### ReviewItem 구조

```javascript
vizcore.Review.ReviewItem = {
    origin_id: undefined,
    id: undefined,
    itemType: vizcore.Enum.REVIEW_TYPES.NONE,
    title: undefined,
    description: undefined,
    visible: true,
    selection: false,
    header: {
        icon: { image, size, offset, rect, onClick },
        text: { value: [] },
        style: { font: { face: "Arial", size, color } }
    },
    text: { position: { x, y }, value },
    // ...
};
```

---

## 10. Note (노트/주석)

2D, 3D, Surface 노트를 생성합니다.

| 메서드 | 설명 |
|--------|------|
| `Add2DNote(text, position)` | 2D 노트 추가 |
| `Add3DNote(text, position)` | 3D 공간 노트 추가 |
| `AddSurfaceNote()` | 표면 노트 추가 (클릭 지점 기준) |
| `AddSurfaceNoteWithObjectName()` | 객체명 포함 표면 노트 추가 |
| `DeleteAll()` | 전체 노트 삭제 |

---

## 11. Measure (측정)

거리, 각도, 좌표 등 다양한 측정 기능을 제공합니다.

### 기본 측정

| 메서드 | 설명 |
|--------|------|
| `AddPosition()` | 좌표 측정 |
| `AddDistance()` | 두 점 거리 측정 |
| `AddAngle()` | 각도 측정 |

### 축 방향 거리 측정

| 메서드 | 설명 |
|--------|------|
| `AddXAxisDistance()` | X축 거리 측정 |
| `AddYAxisDistance()` | Y축 거리 측정 |
| `AddZAxisDistance()` | Z축 거리 측정 |

### 링크/스마트 측정

| 메서드 | 설명 |
|--------|------|
| `AddLinkedDistance()` | 링크 거리 측정 |
| `AddLinkedArea()` | 링크 면적 측정 |
| `AddSmartAxisDistance()` | 스마트 축 거리 측정 |
| `AddOnePointFixedDistance()` | 고정점 기준 거리 측정 |
| `AddHorizontalityDistance()` | 수평 거리 측정 |

### 표면/객체 기반 측정

| 메서드 | 설명 |
|--------|------|
| `AddSurfaceDistance()` | 표면 거리 측정 |
| `AddSurfaceMinDistance()` | 표면 최소 거리 측정 |
| `AddSurfacePointMinDistance()` | 표면-점 최소 거리 측정 |
| `AddObjectMinDistance()` | 객체 간 최소 거리 측정 |
| `AddCylinderCylinderCrossPoint()` | 실린더 간 교차점 측정 |
| `AddCylinderPlaneDistance()` | 실린더-평면 거리 측정 |

### 기타

| 메서드 | 설명 |
|--------|------|
| `DeleteAll()` | 전체 측정 삭제 |
| `SetTranslateSubType(type)` | 측정 변환 하위 타입 설정 |

---

## 12. Section (단면)

3D 모델의 단면 절단 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `Create(type)` | 단면 생성 (SectionType 지정) |
| `CreateSelectBox()` | 선택 박스 단면 생성 |
| `Clear()` | 단면 제거 |
| `Show(visible)` | 단면 표시/숨김 |
| `ShowPlane(visible)` | 단면 평면 표시 |
| `Inverse()` | 단면 방향 반전 |
| `IsClipping()` | 클리핑 활성 여부 |
| `ChangeColor(color)` | 단면 색상 변경 |
| `GetPlaneColor()` | 단면 평면 색상 조회 |

---

## 13. DrawingMarkup (2D 드로잉 마크업)

화면 위에 2D 도형/텍스트를 그리는 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `EnterDrawMode()` | 드로잉 모드 진입 |
| `ExitDrawMode()` | 드로잉 모드 종료 |
| `Add()` | 드로잉 추가 |
| `AddText(text)` | 텍스트 추가 |
| `EditDrawingText(id, text)` | 드로잉 텍스트 편집 |
| `SetDrawingColor(color)` | 드로잉 색상 설정 |
| `GetDrawingColor()` | 드로잉 색상 조회 |
| `SetDrawingThickness(thickness)` | 드로잉 두께 설정 |
| `GetDrawingThickness()` | 드로잉 두께 조회 |
| `SetDrawingText(text)` | 드로잉 텍스트 설정 |

---

## 14. Snapshot (스냅샷)

현재 뷰의 화면 캡처 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `Add()` | 현재 화면 스냅샷 추가 |

---

## 15. ShapeDrawing (형상 드로잉)

3D 공간에 기본 형상을 배치하는 기능입니다.

관련 함수 (최상위에서 호출):
- `AddBox()` / `AddBoxByBox()` - 박스 추가
- `AddCylinder()` - 실린더 추가
- `AddSphere()` - 구 추가
- `AddPlane()` - 평면 추가
- `AddLine()` / `AddLines()` - 선 추가
- `AddCircle()` - 원 추가

---

## 16. Markup3D (3D 마크업)

3D 공간에 마크업을 배치하는 기능입니다.

---

## 17. Walkthrough (워크스루)

1인칭 시점 워크스루 네비게이션입니다.

| 메서드 | 설명 |
|--------|------|
| `Enable(enable)` | 워크스루 모드 활성화/비활성화 |
| `Action(state)` | 이동 동작 수행 (ACTION_STATE) |
| `EndAction(state)` | 이동 동작 종료 |
| `UseAvatar(enable)` | 아바타 사용 여부 |
| `Panel(visible)` | 워크스루 패널 표시 |
| `SetWalkthroughPanelVisible(visible)` | 패널 가시성 설정 |
| `IsWalkthroughPanelVisible()` | 패널 가시성 조회 |

---

## 18. Fly (비행 모드)

비행 시점 네비게이션입니다.

| 메서드/속성 | 설명 |
|------------|------|
| `Enable(enable)` | 비행 모드 활성화/비활성화 |
| `MovementSpeed` | 이동 속도 |
| `AroundSpeed` | 회전 속도 |

---

## 19. Frame (프레임)

| 메서드 | 설명 |
|--------|------|
| `Show(visible)` | 프레임 표시/숨김 |

---

## 20. ViewCube (뷰큐브)

3D 뷰 방향을 나타내는 뷰큐브 컨트롤입니다.

| 메서드 | 설명 |
|--------|------|
| `Show(visible)` | 뷰큐브 표시/숨김 |
| `IsVisible()` | 뷰큐브 가시성 조회 |

---

## 21. MiniMap (미니맵)

미니맵 패널을 관리합니다.

| 메서드 | 설명 |
|--------|------|
| `CreateMiniMapPanel()` | 미니맵 패널 생성 |
| `Show(visible)` | 미니맵 표시/숨김 |

---

## 22. Texture (텍스처)

| 속성 | 설명 |
|------|------|
| `Warning` | 텍스처 경고 관련 |

---

## 23. Event Handlers (이벤트 핸들러)

### 이벤트 등록/해제

`EventHandler` 객체를 통해 이벤트를 등록합니다.

```javascript
vizcore.EventHandler.addEventListener(eventType, callback);
vizcore.EventHandler.removeEventListener(eventType, callback);
vizcore.EventHandler.hasEventListener(eventType);
vizcore.EventHandler.dispatchEvent(event);
```

### 콜백 이벤트 목록

아래 `On~` 함수를 통해 이벤트 콜백을 등록합니다.

#### 모델/객체 이벤트

| 이벤트 핸들러 | 설명 |
|-------------|------|
| `OnObject3DSelected` | 3D 객체 선택 시 |
| `OnObject3DDeselected` | 3D 객체 선택 해제 시 |
| `OnObjectMouseEnter` | 객체 위에 마우스 진입 시 |
| `OnObjectMouseOver` | 객체 위에 마우스 오버 시 |
| `OnObjectMouseOut` | 객체에서 마우스 이탈 시 |
| `OnLoadingProgress` | 모델 로딩 진행률 |

#### 뷰/카메라 이벤트

| 이벤트 핸들러 | 설명 |
|-------------|------|
| `OnViewDefaultContextMenuEvent` | 컨텍스트 메뉴 이벤트 |
| `OnViewDefaultMouseDownEvent` | 마우스 다운 |
| `OnViewDefaultMouseUpEvent` | 마우스 업 |
| `OnViewDefaultMouseMoveEvent` | 마우스 이동 |
| `OnViewDefaultMouseDoubleClickEvent` | 마우스 더블클릭 |
| `OnViewDefaultMouseWheelEvent` | 마우스 휠 |
| `OnViewDefaultKeyUpEvent` | 키보드 키 업 |
| `OnViewPickPosition` | 뷰 위치 피킹 |
| `OnArrivedPosition` | 카메라 이동 완료 |
| `OnMoveStartPosition` | 카메라 이동 시작 |
| `OnCameraModeChangedEvent` | 카메라 모드 변경 |
| `OnViewCubeSelected` | 뷰큐브 선택 |
| `OnBoxSelected` | 선택 박스 이벤트 |

#### 리뷰/측정 이벤트

| 이벤트 핸들러 | 설명 |
|-------------|------|
| `OnReviewChangedEvent` | 리뷰 변경 시 |
| `OnReviewClickEvent` | 리뷰 클릭 시 |
| `OnMeasureFinished` | 측정 완료 시 |
| `OnSmartAxisMeasureResult` | 스마트 축 측정 결과 |

#### UI 이벤트

| 이벤트 핸들러 | 설명 |
|-------------|------|
| `OnResizeEvent` | 리사이즈 이벤트 |
| `OnResizeEndEvent` | 리사이즈 종료 |
| `OnToolbarMoveEvent` | 툴바 이동 |
| `OnCloseButtonEvent` | 닫기 버튼 |

### EVENT_TYPES 상수

```javascript
vizcore.Enum.EVENT_TYPES = {
    Model_LoadProgress: 1,
    Model_ObjectSelected: 2,
    Model_ObjectDeselected: 3,
    Model_ShapeDrawingObjectSelected: 4,
    Model_ShapeDrawingObjectDeselected: 5,
    View_ContextMenu: 6,
    Review_Changed: 7,
    Review_Click: 8,
    Keyboard_Down: 9,
    Keyboard_Up: 10,
    Keyboard_Press: 11,
    Mouse_Down: 12,
    Mouse_Up: 13,
    Mouse_Move: 14,
    Mouse_Wheel: 15,
    Mouse_DbClick: 16,
    View_CustomSelectBox: 17,
    View_ObjectMouseEnter: 18,
    View_ObjectMouseOver: 19,
    View_ObjectMouseOut: 20,
    View_PickPosition: 21,
    View_ArrivedPosition: 22,
    View_MoveStartPosition: 23,
    ViewCube_Selected: 24,
    // ...
}
```

---

## 24. Enum (열거형 상수)

`vizcore.Enum` 객체를 통해 접근합니다.

### UI_TYPE

UI 레이아웃 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | -1 | UI 없음 |
| `RIBBONBAR` | 0 | 리본바 UI |
| `TOOLBAR` | 1 | 툴바 UI |
| `RIBBONBAR_SIMPLE` | 2 | 간소화 리본바 UI |

### THEME_TYPE

테마 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `LIGHT` | 0 | 밝은 테마 |
| `DARK` | 1 | 어두운 테마 |
| `LIGHT_ORANGE` | 2 | 밝은 오렌지 테마 |
| `DARK_ORANGE` | 3 | 어두운 오렌지 테마 |

### RENDER_MODES

렌더링 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Smooth` | 0 | 스무스 렌더링 |
| `Xray` | 1 | X-ray 투시 |
| `Plastic` | 2 | 플라스틱 재질 |
| `Transparent` | 3 | 투명 |
| `Hidden` | 4 | 숨김 |
| `GrayScale` | 5 | 그레이스케일 |
| `WireFrame` | 6 | 와이어프레임 |

### PROJECTION_MODES

투영 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Perspective` | 0 | 원근 투영 |
| `Orthographic` | 1 | 직교 투영 |

### BackgroundModes

배경 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `COLOR_ONE` | 0 | 단색 |
| `COLOR_TWO_HOR` | 1 | 2색 수평 그라데이션 |
| `COLOR_TWO_HOR_REVERSE` | 2 | 2색 수평 그라데이션 (반전) |
| `COLOR_TWO_VER` | 3 | 2색 수직 그라데이션 |
| `COLOR_TWO_VER_REVERSE` | 4 | 2색 수직 그라데이션 (반전) |
| `COLOR_TWO_CHOR` | 5 | 2색 중앙 수평 |
| `COLOR_TWO_CHOR_REVERSE` | 6 | 2색 중앙 수평 (반전) |
| `COLOR_TWO_CVER` | 7 | 2색 중앙 수직 |
| `COLOR_TWO_CVER_REVERSE` | 8 | 2색 중앙 수직 (반전) |
| `COLOR_TWO_CENTER` | 9 | 2색 중앙 방사형 |
| `COLOR_TWO_CORNER` | 10 | 2색 코너 방사형 |

### CameraDirection

카메라 방향 프리셋입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `ISO_PLUS` | 0 | ISO+ |
| `ISO_MINUS` | 1 | ISO- |
| `X_PLUS` | 2 | X+ |
| `X_MINUS` | 3 | X- |
| `Y_PLUS` | 4 | Y+ |
| `Y_MINUS` | 5 | Y- |
| `Z_PLUS` | 6 | Z+ |
| `Z_MINUS` | 7 | Z- |
| `FRONT_RIGHT` | 9 | 전면 우측 |
| `FRONT_LEFT` | 10 | 전면 좌측 |
| `FRONT_TOP` | 11 | 전면 상단 |
| `FRONT_BOTTOM` | 12 | 전면 하단 |
| `BACK_RIGHT` ~ `BACK_LEFT_BOTTOM` | 13~28 | 기타 방향 조합 |

### CameraControlModeKind

카메라 조작 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `FreeRotate` | 0 | 자유 회전 |
| `PivotRotate` | 1 | 피벗 회전 |
| `LimitRotate` | 2 | 제한 회전 |
| `Pan` | 3 | 패닝 |
| `ClassicRotate` | 4 | 클래식 회전 |

### ControlModeKind

인터랙션 제어 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `DISABLE` | 0 | 비활성 |
| `NORMAL` | 1 | 일반 |
| `MARKUP` | 2 | 마크업 |
| `DRAWING` | 3 | 드로잉 |
| `NOTE` | 4 | 노트 |
| `SCREENBOX` | 5 | 스크린박스 |
| `SECTION` | 6 | 단면 |
| `WALKTHROUGH` | 7 | 워크스루 |
| `OBJECTTRANSFORM` | 8 | 객체 변환 |
| `MINIMAP` | 9 | 미니맵 |
| `FLY` | 10 | 비행 |
| `MAX` | 11 | 최대값 |

### SELECT_UNIT

선택 단위입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Body` | 0 | Body 단위 |
| `Part` | 1 | Part 단위 |
| `Assembly` | 2 | Assembly 단위 |
| `Level` | 3 | Level 단위 |

### OBJECT3D_FILTER

3D 객체 필터입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `ROOT` | 0 | 루트 |
| `FILE` | 1 | 파일 |
| `ALL` | 2 | 전체 |
| `PART` | 3 | 파트 |
| `SELECTED_TOP` | 4 | 선택 상위 |
| `SELECTED_ALL` | 5 | 선택 전체 |
| `SELECTED_ALL_INCLUDE_BODY` | 6 | 선택 전체 (Body 포함) |
| `LOCKED_HIDDEN` | 7 | 잠금 숨김 |
| `VISIBLE_PART` | 8 | 표시된 파트 |
| `HIDDEN_NODE` | 9 | 숨겨진 노드 |
| `SELECTED_PART` | 10 | 선택된 파트 |
| `LEAF_ASSEMBLY` | 11 | 리프 어셈블리 |
| `PARENT_LEAF_ASSEMBLY` | 12 | 상위 리프 어셈블리 |
| `ASSEMBLY` | 13 | 어셈블리 |
| `ALL_INCLUDE_BODY` | 14 | 전체 (Body 포함) |
| `VISIBLE_BODY` | 15 | 표시된 Body |

### SectionType

단면 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `XPlus` | 0 | X+ 방향 |
| `XMinus` | 1 | X- 방향 |
| `YPlus` | 2 | Y+ 방향 |
| `YMinus` | 3 | Y- 방향 |
| `ZPlus` | 4 | Z+ 방향 |
| `ZMinus` | 5 | Z- 방향 |
| `InBox` | 6 | 박스 내부 |
| `OutBox` | 7 | 박스 외부 |

### ENTITY_TYPES

엔티티 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `EntUnknown` | 0 | 알 수 없음 |
| `EntFileHeader` | 100 | 파일 헤더 |
| `EntAssembly` | 500 | 어셈블리 |
| `EntPart` | 501 | 파트 |
| `EntBody` | 507 | Body |
| `EntMeshBlock` | 510 | 메시 블록 |
| `EntFolder` | 513 | 폴더 |
| 기타 | 502~3000 | CurveBSpline, SurfNurbs 등 |

### REVIEW_TYPES

리뷰 아이템 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | 0 | 없음 |
| `RK_MEASURE_POS` | 1 | 좌표 측정 |
| `RK_MEASURE_DISTANCE` | 2 | 거리 측정 |
| `RK_MEASURE_ANGLE` | 3 | 각도 측정 |
| `RK_SURFACE_NOTE` | 4 | 표면 노트 |
| `RK_2D_NOTE` | 5 | 2D 노트 |
| `RK_3D_NOTE` | 6 | 3D 노트 |
| `RK_PATH` | 7 | 경로 |
| `RK_TOOLTIP_NOTE` | 8 | 툴팁 노트 |
| `RK_MEASURE_OBJECTMINDISTANCE` | 9 | 객체 최소 거리 |
| `RK_MEASURE_NORMALDISTANCE` | 10 | 법선 거리 |
| `RK_MEASURE_HORIZONTALITYDISTANCE` | 11 | 수평 거리 |
| `RK_SKETCH` | 19 | 스케치 |
| `RK_MEASURE_SMART_AXIS_DISTANCE` | 20 | 스마트 축 거리 |
| 기타 | 12~25+ | 각 축별 거리 측정 등 |

### SKETCH_TYPES

스케치 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | 0 | 없음 |
| `FREE` | 1 | 자유 곡선 |
| `LINE` | 2 | 직선 |
| `RECT` | 3 | 사각형 |
| `CIRCLE` | 4 | 원 |
| `TEXT` | 5 | 텍스트 |

### MarkupModeKind

마크업 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | 0 | 없음 |
| `SURFACE_NOTE` | 1 | 표면 노트 |
| `NOTE` | 2 | 노트 |
| `POSITION` | 3 | 좌표 |
| `DISTANCE` | 4 | 거리 |
| `ANGLE` | 5 | 각도 |
| `LINKED_AREA` | 6 | 링크 면적 |
| `X_AXIS_DISTANCE` ~ `ZX_AXIS_DISTANCE` | 7~12 | 축별 거리 |
| `LINKED_DISTANCE` | 13 | 링크 거리 |
| `ONE_POINT_FIXED_DISTANCE` | 17 | 고정점 거리 |
| `HORIZONTALITY_DISTANCE` | 18 | 수평 거리 |
| `CYLINDER_CYLINDER_CROSS_POINT` | 19 | 실린더 교차점 |
| `CYLINDER_PLANE_DISTANCE` | 20 | 실린더-평면 거리 |
| `SURFACE_DISTANCE` | 21 | 표면 거리 |
| `SURFACE_MIN_DISTANCE` | 22 | 표면 최소 거리 |
| `SURFACE_POINT_MIN_DISTANCE` | 23 | 표면-점 최소 거리 |
| `OBJECT_MIN_DISTANCE` | 24 | 객체 최소 거리 |
| `SMART_AXIS_DISTANCE` | 25+ | 스마트 축 거리 |

### SelectionVisibleMode

선택 시 가시화 모드입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `SHADED` | 0 | 셰이딩 |
| `BOUNDBOX` | 1 | 바운딩박스 |
| `NONE` | 2 | 없음 |
| `HIGHLIGHT_SHADED` | 3 | 하이라이트 셰이딩 |
| `EDGE` | 4 | 엣지 |

### SelectionObject3DTypes

선택 객체 3D 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | 0 | 없음 |
| `ALL` | 1 | 전체 |
| `OPAQUE_OBJECT` | 2 | 불투명 객체 |
| `TRANSPARENT_OBJECT` | 3 | 투명 객체 |
| `CHANGE_COLOR_OBJECT` | 4 | 색상 변경 객체 |

### ACTION_STATE

워크스루/비행 동작 상태입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `FORWARD` | 0 | 전진 |
| `BACKWARD` | 1 | 후진 |
| `LEFT` | 2 | 좌측 |
| `RIGHT` | 3 | 우측 |
| `UP` | 4 | 상승 |
| `DOWN` | 5 | 하강 |
| `TURN_LEFT` | 6 | 좌회전 |
| `TURN_RIGHT` | 7 | 우회전 |
| `ZOOM_IN` | 8 | 줌인 |
| `ZOOM_OUT` | 9 | 줌아웃 |

### ALIGN

정렬 위치입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `TOP_LEFT` | 0 | 좌상단 |
| `TOP_CENTER` | 1 | 상단 중앙 |
| `TOP_RIGHT` | 2 | 우상단 |
| `MIDDLE_LEFT` | 3 | 좌측 중앙 |
| `MIDDLE_CENTER` | 4 | 중앙 |
| `MIDDLE_RIGHT` | 5 | 우측 중앙 |
| `BOTTOM_LEFT` | 6 | 좌하단 |
| `BOTTOM_CENTER` | 7 | 하단 중앙 |
| `BOTTOM_RIGHT` | 8 | 우하단 |

### VIEWCUBE_POSITIONS

뷰큐브 위치입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `LEFT_TOP` | 0 | 좌상단 |
| `RIGHT_TOP` | 1 | 우상단 |
| `LEFT_BOTTOM` | 2 | 좌하단 |
| `RIGHT_BOTTOM` | 3 | 우하단 |

### VISIBLE_UNIT

가시성 단위입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Body` | 0 | Body 단위 |
| `Part` | 1 | Part 단위 |

### RENDER_PRIORITY

렌더 우선순위입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `DISTANCE` | 0 | 거리 기반 |
| `LOD` | 1 | LOD 기반 |
| `SHUFFLE` | 2 | 셔플 |

### LANGUAGE_KEY

언어 키입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `KOREAN` | 0 | 한국어 |
| `ENGLISH` | 1 | 영어 |

### AngleFormat

각도 형식입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `RADIAN` | 0 | 라디안 |
| `DEGREE` | 1 | 도(Degree) |

### WebAssembly_Kind

WebAssembly 모듈 종류입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `VIZCore3D` | 0 | 3D 렌더링 코어 |
| `Loader` | 1 | 모델 로더 |
| `VIZCoreUtil` | 2 | 유틸리티 |

### ImportFiledataKind

파일 데이터 종류입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Unknown` | 0 | 알 수 없음 |
| `Header` | 1 | 헤더 |
| `Structure` | 2 | 구조 |
| `Meshblock` | 3 | 메시 블록 |
| `Property` | 4 | 속성 |
| `Material` | 5 | 재질 |

### ImportFileTagDataType

파일 태그 데이터 타입입니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `None` | 0 | 없음 |
| `Boolean` | 1 | 불리언 |
| `Int` | 2 | 정수 |
| `Float` | 3 | 실수 |
| `String` | 4 | 문자열 |
| `UTF8` | 5 | UTF-8 문자열 |
| `UTF8Byte4` | 6 | UTF-8 (4바이트) |

### UI 관련 Enum

```javascript
OBJECT_TYPE:   { TAB: 0, GROUP: 1, BUTTON: 2 }
OBJECT_SIZE:   { SMALL: 0, LARGE: 1, ALL: 2 }
BUTTON_STYLE:  { NORMAL: 0, CHECK: 1, COMBO: 2, CUSTOM: 3 }
STATUS_TYPE:   { NORMAL: 0, INFO: 1, WARNING: 2 }
TOOLBAR_POS:   { LEFT: 0, TOP: 1, RIGHT: 2, BOTTOM: 3 }
EXPAND_BUTTON_POS: { LEFT: 0, CENTER: 1, RIGHT: 2 }
```

---

## 부록: 빠른 참조 예시

### 모델 열기 및 뷰 설정

```javascript
vizcore.Model.OpenFile("mymodel", "./model/plant.vizw", (e) => {
    // 전체 모델 맞추기
    vizcore.View.FitAll();
    // 투영 모드: 원근 투영
    vizcore.View.SetProjection(vizcore.Enum.PROJECTION_MODES.Perspective);
    // 렌더 모드: Smooth
    vizcore.View.SetRenderMode(vizcore.Enum.RENDER_MODES.Smooth);
    // 배경색 설정
    vizcore.View.SetBackgroundMode(vizcore.Enum.BackgroundModes.COLOR_TWO_VER);
});
```

### 객체 선택 및 색상 변경

```javascript
// Part 단위로 선택 설정
vizcore.Selection.Unit = vizcore.Enum.SELECT_UNIT.Part;

// 선택된 객체 색상 변경
let selected = vizcore.Object3D.GetSelectedObject3D();
vizcore.Object3D.Color.SetColor(selected, new vizcore.Color(255, 0, 0, 255));
```

### 단면 절단

```javascript
// Z+ 방향 단면 생성
vizcore.Section.Create(vizcore.Enum.SectionType.ZPlus);
// 단면 색상 변경
vizcore.Section.ChangeColor(new vizcore.Color(0, 255, 0, 128));
```

### 이벤트 등록

```javascript
// 객체 선택 이벤트
vizcore.Object3D.OnObject3DSelected = function(data) {
    console.log("선택된 객체:", data);
};

// 로딩 진행률
vizcore.View.OnLoadingProgress = function(progress) {
    console.log("로딩:", progress + "%");
};
```

---

> **참고**: 이 문서는 VIZWide3D V3.0.26.205의 minified/webpack 번들(`VIZCore3D.js`)에서 외부 노출 API를 정적 분석하여 작성되었습니다. 파라미터의 정확한 타입이나 반환값 등 세부 사항은 SOFTHILLS 공식 문서를 참조하시기 바랍니다.
