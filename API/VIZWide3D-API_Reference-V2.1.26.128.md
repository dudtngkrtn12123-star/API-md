# VIZWide3D V2.1.26.128 API Reference

> **제품**: VIZWide3D - 웹 기반 3D Visualization 컴포넌트
> **제조사**: SOFTHILLS
> **기술 스택**: JavaScript (ES Module) + WebAssembly (`.wasm`) + jQuery
> **버전**: V2.1.26.128

---

## 목차

1. [개요](#1-개요)
2. [파일 구조](#2-파일-구조)
3. [초기화](#3-초기화)
4. [Configuration (설정)](#4-configuration-설정)
5. [Model (모델 파일 관리)](#5-model-모델-파일-관리)
6. [View (뷰 제어)](#6-view-뷰-제어)
7. [Object3D (3D 객체 관리)](#7-object3d-3d-객체-관리)
8. [Review (리뷰 관리)](#8-review-리뷰-관리)
9. [Animation (애니메이션)](#9-animation-애니메이션)
10. [Section (단면)](#10-section-단면)
11. [ShapeDrawing (형상 드로잉)](#11-shapedrawing-형상-드로잉)
12. [Frame (프레임/그리드)](#12-frame-프레임그리드)
13. [Disassembly (분해)](#13-disassembly-분해)
14. [GeometryUtility (기하 유틸리티)](#14-geometryutility-기하-유틸리티)
15. [Group (그룹)](#15-group-그룹)
16. [AnalysisResult (해석 결과)](#16-analysisresult-해석-결과)
17. [Event Handlers (이벤트 핸들러)](#17-event-handlers-이벤트-핸들러)
18. [Enum (열거형 상수)](#18-enum-열거형-상수)

---

## 1. 개요

VIZWide3D V2는 웹 브라우저에서 대용량 3D CAD 모델을 시각화하기 위한 JavaScript/WebAssembly 기반 컴포넌트입니다. V3와 달리 **개별 ES Module 소스 파일**로 구성되며, jQuery 의존성이 있습니다.

### 핵심 아키텍처

```
VIZ3DCore (vizcore)
├── Configuration          # 초기 설정
├── Model                  # 모델 파일 로드/관리
├── View                   # 뷰 제어
│   ├── Control            # 카메라 조작 모드
│   ├── Xray               # X-ray 모드
│   ├── ViewCube           # 뷰큐브
│   ├── Sky                # 스카이박스
│   ├── Fly                # 비행 모드
│   ├── Walkthrough        # 워크스루
│   ├── MultiCamera        # 멀티 카메라
│   └── Weather            # 날씨 효과 (비, 눈, 구름, 안개)
├── Object3D               # 3D 객체 관리
│   ├── Find               # 노드 검색
│   ├── Color              # 색상 제어
│   ├── Material           # 재질 제어
│   ├── GeometryProperty   # 기하 속성
│   ├── Transform          # 변환
│   ├── CustomEdge         # 커스텀 엣지
│   └── UDA                # 사용자 정의 속성
├── Review                 # 리뷰 관리
│   ├── Measure            # 측정
│   ├── Note               # 노트
│   ├── UserView           # 사용자 뷰
│   ├── DrawingMarkup      # 2D 드로잉 마크업
│   └── Snapshot           # 스냅샷
├── Animation              # 애니메이션
├── Section                # 단면
├── ShapeDrawing           # 형상 드로잉
│   ├── Color              # 형상 색상
│   └── Material           # 형상 재질
├── Frame                  # 프레임/그리드
├── Disassembly            # 분해
├── GeometryUtility        # 기하 유틸리티 (Osnap)
├── Group                  # 그룹 관리
├── AnalysisResult         # 해석 결과 (Abaqus)
├── Watermark              # 워터마크
├── ContextMenu            # 컨텍스트 메뉴
└── Enum                   # 열거형 상수
```

### V3 대비 주요 차이점

| 항목 | V2.1 | V3.0 |
|------|------|------|
| 파일 구성 | 개별 JS 소스 파일 | 단일 webpack 번들 |
| jQuery 의존 | 있음 (jquery-3.2.1) | 없음 |
| 모듈 방식 | ES Module (import/export) | ES Module |
| 모델 열기 | `OpenHeader(url, key, onload)` | `OpenFile(key, url, onload, onerror)` |
| 날씨 효과 | Weather (비/눈/구름/안개) | 미포함 |
| 해석 결과 | AnalysisResult (Abaqus) | 미포함 |
| 분해 기능 | Disassembly | 미포함 |
| 그룹 관리 | Group | 미포함 |
| RENDER_MODES 값 | 문자열 ('Smooth') | 숫자 (0) |
| UI_TYPE | NONE, RIBBONBAR, TOOLBAR | + RIBBONBAR_SIMPLE |

---

## 2. 파일 구조

```
VIZWide3D V2.1.26.128/
├── index.html                          # 샘플 HTML (진입점)
├── favicon.ico
├── web.config
└── VIZCore3D/
    ├── VIZCore.js                      # 메인 모듈 (VIZ3DCore 클래스)
    ├── Enum.js                         # 열거형 상수
    ├── Configuration.js                # 설정 클래스
    ├── ValueObject.js                  # 값 객체 (Color, Vector3, Matrix4, BBox 등)
    ├── View.js                         # 뷰 핵심 로직
    ├── Camera.js                       # 카메라
    ├── Control.js                      # 입력 제어
    ├── Data.js                         # 데이터 관리
    ├── Renderer.js / RenderWGL.js      # WebGL 렌더러
    ├── Loader.js / VIZWLoader.js       # 모델 로더
    ├── Measure.js                      # 측정 핵심
    ├── Review.js / ReviewPanel.js      # 리뷰 데이터/패널
    ├── Animation.js                    # 애니메이션
    ├── Clipping.js                     # 클리핑/단면
    ├── Drawing.js                      # 드로잉
    ├── Avatar.js                       # 워크스루 아바타
    ├── Sketch.js                       # 스케치
    ├── ViewCube.js                     # 뷰큐브
    ├── Compass.js                      # 방향계
    ├── Grid.js                         # 프레임/그리드
    ├── Disassembly.js                  # 분해
    ├── Group.js                        # 그룹
    ├── Abaqus.js / AnalysisView.js     # 해석 결과
    ├── CustomObject.js                 # 커스텀 3D 오브젝트
    ├── ColorMap.js / ColorPicker.js    # 색상 매핑/피커
    ├── Material.js                     # 재질
    ├── Property.js / SHPropertyTree.js # 속성 트리
    ├── Toolbar.js / Panel.js           # UI 도구
    ├── ContextMenu.js                  # 컨텍스트 메뉴
    ├── Language.js                     # 다국어
    ├── Manager/                        # 공개 API 인터페이스
    │   ├── IModelManager.js
    │   ├── IViewManager.js
    │   ├── IObject3DManager.js
    │   ├── IReviewManager.js
    │   ├── ISectionManager.js
    │   ├── IAnimationManager.js
    │   ├── IShapeDrawingManager.js
    │   ├── IFrameManager.js
    │   ├── IDisassemblyManager.js
    │   ├── IGroupManager.js
    │   ├── IGeometryUtilityManager.js
    │   ├── IAnalysisResultManager.js
    │   ├── IMeasureManager.js
    │   ├── INoteManager.js
    │   ├── IDrawingMarkupManager.js
    │   ├── ISnapshotManager.js
    │   ├── IColorManager.js
    │   ├── ITransformManager.js
    │   ├── IUDAManager.js
    │   ├── IControlManager.js
    │   ├── IFlyManager.js
    │   ├── IWalkthroughManager.js
    │   ├── IViewCubeManager.js
    │   ├── IXrayManager.js
    │   ├── ISkyManager.js
    │   ├── IWeatherManager.js
    │   ├── IMaterialManager.js
    │   ├── IMultiCameraManager.js
    │   └── ISnapshotManager.js
    ├── Control/                        # UI 컨트롤 모드별 핸들러
    ├── Resource/                       # 리소스 (CSS, 이미지, 아바타)
    ├── lib/
    │   ├── jquery/jquery-3.2.1.js
    │   └── shdcore/shdcore.wasm        # WebAssembly 코어
    └── MODEL/                          # 샘플 모델
```

---

## 3. 초기화

### 기본 사용법

```javascript
import VIZ3DCore from "./VIZCore3D/VIZCore.js";
import { VIZCore } from "./VIZCore3D/VIZCore.js";

let view = document.getElementById("view");
view.className = "VIZCore";
let vizcore = new VIZ3DCore(view);

let option = {
    event: {
        onConfiguration: () => {
            vizcore.Configuration.Default.Path = "./VIZCore3D/";
            vizcore.Configuration.Default.WebAssembly.Path = "./VIZCore3D/lib/shdcore/shdcore.wasm";
        },
        onBefore: () => {
            // Init 전 호출
        },
        onInit: () => {
            // 초기화 완료
            let context = new vizcore.ContextMenu(view, vizcore, VIZCore);
            vizcore.Model.OpenHeader(
                "VIZCore3D/Model/toycar/vizw/toycar_wh.vizw",
                "Sample",
                onModelLoadingCompleted
            );
        }
    }
};

vizcore.Init(option);
```

### 최상위 유틸리티 메서드

| 메서드 | 설명 |
|--------|------|
| `vizcore.Init(option)` | 초기화 |
| `vizcore.BeginUpdate()` | 렌더링 잠금 (일괄 업데이트 시작) |
| `vizcore.EndUpdate()` | 렌더링 잠금 해제 및 갱신 |
| `vizcore.Refresh()` | 렌더링 갱신 |
| `vizcore.Resize()` | 리사이즈 처리 |
| `vizcore.Draw()` | 렌더링 실행 |
| `vizcore.Render()` | 뷰 갱신 |
| `vizcore.Clear()` | 뷰 컨테이너 해제 |
| `vizcore.Connect()` | 라이선스 서버 연결 |
| `vizcore.Disconnect()` | 라이선스 서버 연결 해제 |
| `vizcore.SetUserInfo(info)` | 사용자/라이선스 정보 설정 |
| `vizcore.SetRepeatRender(enable)` | 반복 렌더링 설정 |
| `vizcore.GetRepeatRender()` | 반복 렌더링 상태 조회 |

---

## 4. Configuration (설정)

`vizcore.Configuration` 객체로 접근합니다. `onConfiguration` 콜백 내에서 설정합니다.

### Default (기본 경로)

| 속성 | 기본값 | 설명 |
|------|--------|------|
| `Default.Path` | `'./VIZCore3D/'` | VIZCore3D 경로 |
| `Default.Root` | `'./'` | 루트 경로 |
| `Default.WebAssembly.Path` | `'./VIZCore3D/lib/shdcore/shdcore.wasm'` | WebAssembly 경로 |
| `Default.EncodeURI.Enable` | `true` | URI 인코딩 사용 |
| `Default.File.EnableCache` | `true` | 파일 캐시 사용 |

### Render (렌더링)

| 속성 | 기본값 | 설명 |
|------|--------|------|
| `Render.Progressive.Enable` | `true` | 프로그레시브 렌더링 |
| `Render.Progressive.LimitCount` | `1500` | 프로그레시브 오브젝트 수 |
| `Render.Cache.Enable` | `true` | 오브젝트 캐시 |
| `Render.Cache.LimitCount` | `20000000` | 삼각형 캐시 한도 |
| `Render.Priority` | `SHUFFLE` | 렌더 우선순위 |
| `Render.DownloadThreadCount` | `1` | 다운로드 스레드 수 |
| `Render.CoordinateAxis.Visible` | `true` | 좌표축 표시 |
| `Render.Compass3D.Visible` | `false` | 3D 방향계 표시 |
| `Render.Compass2D.Visible` | `false` | 2D 방향계 표시 |
| `Render.Pivot.Visible` | `true` | 피벗 표시 |
| `Render.Pivot.Color` | `Color(255,0,0,255)` | 피벗 색상 |
| `Render.Background.Mode` | `COLOR_TWO_HOR_REVERSE` | 배경 모드 |
| `Render.Edge.Color` | `Color(0,0,0,200)` | 엣지 색상 |

### Model (모델 선택)

| 속성 | 기본값 | 설명 |
|------|--------|------|
| `Model.Selection.Color` | `Color(255,0,0,255)` | 선택 색상 |
| `Model.Selection.Unit` | `SELECT_UNIT.Body` | 선택 단위 |
| `Model.Selection.Kind` | `SelectionObject3DTypes.ALL` | 선택 종류 |
| `Model.Selection.Mode` | `SelectionVisibleMode.SHADED` | 선택 표시 모드 |
| `Model.Selection.Duplicate` | `0` | 중복 선택 동작 |

### Control (제어)

| 속성 | 기본값 | 설명 |
|------|--------|------|
| `Control.Lock` | `false` | 카메라 제어 잠금 |
| `Control.RotateFactor` | `65` | 회전 속도 (1~100) |
| `Control.UseAutoFit` | `true` | 더블클릭 자동 피팅 |
| `Control.FitMargineRate` | `0.1` | 피팅 여백 비율 |
| `Control.InitFitAll` | `false` | 초기 로드 시 FitAll |
| `Control.Fly.MovementSpeed` | `4.0` | 비행 이동 속도 (M) |
| `Control.Fly.AroundSpeed` | `15.0` | 비행 회전 속도 (도) |

### 기타 설정

| 속성 | 설명 |
|------|------|
| `Type` | UI 타입 (`RIBBONBAR`, `TOOLBAR`) |
| `Language` | 언어 (`KOREAN`, `ENGLISH`) |
| `Tree.Use` / `Tree.Visible` | 모델 트리 사용/표시 |
| `Property.Use` | 속성 패널 사용 |
| `Loader.MeshLoadingTime` | 메시 로딩 시점 |
| `Loader.LoadingCompletedTime` | 로딩 완료 시점 |
| `ContextMenu.Use` | 컨텍스트 메뉴 사용 |
| `Walkthrough.Panel.Visible` | 워크스루 패널 표시 |
| `Section.Style.Color` | 단면 색상 |
| `ViewCube.Language` | 뷰큐브 언어 |

---

## 5. Model (모델 파일 관리)

### 메서드

| 메서드 | 시그니처 | 설명 |
|--------|---------|------|
| `OpenHeader` | `(url, key, onload)` | Header 파일로 모델 열기 (VIZWide3D 전용) |
| `AddHeader` | `(fileArray)` | Header 파일 추가 |
| `Open` | `(urlOrObject)` | 모델 파일 열기 |
| `OpenFile` | `(fileObject)` | 모델 파일 열기 |
| `Add` | `(fileArray)` | 모델 파일 추가 |
| `Close` | `(callback)` | 모든 모델 닫기 |
| `CloseFile` | `(key, callback)` | 특정 파일 닫기 |
| `GetOpenFiles` | `()` → `string[]` | 열린 파일 목록 |
| `GetBoundBox` | `()` → `BBox` | 전체 모델 바운딩박스 |
| `SetDownloadThreadCount` | `(count)` | 다운로드 스레드 수 설정 |

### 이벤트

| 이벤트 | 설명 |
|--------|------|
| `OnModelOpenedEvent(callback)` | 모델 로드 완료 |
| `OnModelClosedEvent(callback)` | 모델 닫기 완료 |
| `OnStreamProgressChangedEvent(callback)` | 다운로드 진행률 |
| `OnStructureCompletedEvent(callback)` | 구조 로딩 완료 |
| `OnPropertyCompletedEvent(callback)` | 속성 로딩 완료 |
| `OnExceptionEvent(callback)` | 예외 발생 |

### OpenHeader 사용 예시

```javascript
let onLoad = function (e, loadType) {
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.STRUCTURE) {
        console.log("구조 로딩 완료");
    }
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.MESH) {
        console.log("메시 로딩 완료");
    }
};

vizcore.Model.OpenHeader("VIZCore3D/Model/sample/sample_wh.vizw", "sample", onLoad);
```

---

## 6. View (뷰 제어)

### 카메라 제어

| 메서드 | 설명 |
|--------|------|
| `FitAll()` | 전체 맞춤 |
| `ResetView()` | 뷰 초기화 |
| `MoveCamera(direction)` | 카메라 이동 (CameraDirection) |
| `CameraZoomIn(ratio)` | 줌인 |
| `CameraZoomOut(ratio)` | 줌아웃 |
| `ZoomSelectedObject(nodeIds, margin)` | 선택 객체 줌 |
| `SetProjection(mode)` | 투영 모드 설정 |
| `BackupCamera()` | 카메라 백업 → id 반환 |
| `RollbackCamera(id)` | 카메라 복원 |
| `DeleteCameraBackupData(id)` | 백업 삭제 |
| `GetBackupCameraList()` | 백업 목록 |
| `GetBackupCameraData(id)` | 백업 데이터 조회 |
| `GetCameraData()` | 현재 카메라 데이터 |
| `SetCameraData(data)` | 카메라 데이터 설정 |
| `SetCameraDataByMatrix(matrix, zoom)` | 행렬로 설정 |
| `SetCameraBaseDirection(direction)` | 기본 방향 설정 |
| `FocusByBoundBox(bbox, margin)` | 바운딩박스 포커스 |
| `FocusObjectByNodeID(nodeId, margin, animation)` | 노드 포커스 |
| `RotateCamera(x, y, z, format)` | 카메라 회전 |
| `RotateCameraByVector(vec3, format)` | 벡터 회전 |
| `RotateCameraByWorldAxis(axis, vec3, format)` | 월드축 회전 |
| `TranslateCameraByVector(vec3)` | 카메라 이동 |
| `TranslateCameraByMatrix(matrix)` | 행렬로 이동 |
| `LockCamera(lock)` | 카메라 잠금 |
| `LockZAxis(lock)` | Z축 고정 |
| `SetLockCameraUpAngle(angle)` | 카메라 상단 각도 제한 |
| `SetLockCameraUpAngleMinMax(min, max)` | 각도 범위 제한 |
| `EnableAnimation(enable)` | 카메라 애니메이션 |

### 렌더링 제어

| 메서드 | 설명 |
|--------|------|
| `SetRenderMode(mode)` | 렌더 모드 (문자열: 'Smooth', 'Xray' 등) |
| `ShowEdge(visible)` | 엣지 표시 |
| `SetEdgeColor(color)` | 엣지 색상 |
| `EnableShadow(enable)` | 그림자 |
| `EnableSSAO(enable)` | SSAO |
| `EnablePhongShading(enable)` | 퐁 셰이딩 |
| `EnableEnvironment(enable)` | 환경맵 |
| `EnableFog(enable)` | 안개 |
| `EnableLogDepth(enable)` | 로그 깊이 버퍼 |
| `SetSelectionXrayMode(enable)` | 선택 X-ray 모드 |

### 배경/조명 제어

| 메서드 | 설명 |
|--------|------|
| `SetBackgroundColor(color1, color2)` | 배경색 설정 |
| `SetBackgroundMode(mode)` | 배경 모드 |
| `SetLightDirection(vec3)` | 조명 방향 |
| `SetLightColor(color)` | 조명 색상 |
| `SetAmbientColor(color)` | 환경광 색상 |

### 선택 설정

| 메서드 | 설명 |
|--------|------|
| `SetSelectionObject3DType(type)` | 선택 객체 타입 |
| `SetSelectionUnit(unit)` | 선택 단위 |
| `SetSelectionLevel(level)` | 선택 레벨 |
| `SetSelectionColor(color)` | 선택 색상 |

### 피벗 제어

| 메서드 | 설명 |
|--------|------|
| `SetPivotPosition(vec3)` | 피벗 위치 설정 |
| `SetPivotVisible(visible)` | 피벗 표시 |
| `SetPivot(enable)` | 피벗 활성화 |
| `LockPivot()` / `UnlockPivot()` | 피벗 잠금 |

### 뷰 방향 프리셋

| 메서드 | 설명 |
|--------|------|
| `ViewISOPlus()` / `ViewISOMinus()` | ISO+ / ISO- |
| `ViewTopPlan()` / `ViewBottomPlan()` | 상/하 평면도 |
| `ViewFrontSection()` / `ViewBackSection()` | 전/후면도 |
| `ViewLeftElevation()` / `ViewRightElevation()` | 좌/우측면도 |
| `ViewISOLeftFrontTop()` ~ `ViewISORightBackBottom()` | ISO 방향 조합 (16방향) |
| `ViewLeftFrontSide()` ~ `ViewBackTopSide()` | 측면 방향 (12방향) |

### 좌표 변환

| 메서드 | 설명 |
|--------|------|
| `WorldToScreen(x, y, z)` | 월드 → 스크린 좌표 |
| `WorldToScreenByVector3(vec3)` | 월드 → 스크린 (Vector3) |
| `ScreenToWorld(x, y, z)` | 스크린 → 월드 좌표 |
| `ScreenToWorldByVector3(vec3)` | 스크린 → 월드 (Vector3) |

### 캡처

| 메서드 | 설명 |
|--------|------|
| `GetCurrentImage(includeReview, bgColor1, bgColor2)` | 현재 화면 Base64 이미지 |

### 오비트 컨트롤

| 메서드 | 설명 |
|--------|------|
| `SetOrbitOutColor(color)` | 외부 궤도 색상 |
| `SetOrbitInColor(color)` | 내부 궤도 색상 |
| `SetOrbitThickness(thickness)` | 궤도 두께 |
| `SetVisibleOrbitControl(visible)` | 궤도 표시 |

### View.Control (카메라 조작 모드)

| 메서드 | 설명 |
|--------|------|
| `EnablePivotRotate(enable)` | 피벗 회전 (Z축 고정) |
| `EnableClassicRotate(enable)` | 클래식 회전 |
| `EnableFreeRotate(enable)` | 자유 회전 |
| `EnableLimitRotate(enable)` | 제한 회전 |
| `EnableCameraRotate(enable)` | 카메라 회전 |
| `EnablePan(enable)` | 패닝 |
| `FixedZoomRatio(enable)` | 고정 줌 비율 |
| `FixedZoomValue(value)` | 고정 줌 값 |
| `RotateValue(value)` | 회전 속도 |
| `InitialState()` | 초기 조작 상태 복원 |
| `Disable()` | 비활성화 |
| `OnCameraModeChangedEvent(callback)` | 모드 변경 이벤트 |

### View.Xray

| 메서드 | 설명 |
|--------|------|
| `Enable(enable)` | X-ray 모드 활성화 |
| `Select(bodyIds, enable)` | 특정 Body X-ray |
| `Clear(bodyIds)` | X-ray 해제 |

### View.ViewCube

| 메서드 | 설명 |
|--------|------|
| `Show(visible)` | 뷰큐브 표시 |
| `IsVisible()` | 가시성 조회 |
| `SetPosition(position, offset)` | 위치 설정 |
| `SetOffset(offset)` | 오프셋 설정 |

### View.Sky

| 메서드 | 설명 |
|--------|------|
| `Enable(enable)` | 스카이박스 활성화 |

### View.Fly

| 메서드 | 설명 |
|--------|------|
| `Enable(enable)` | 비행 모드 활성화 |

### View.Walkthrough

| 메서드 | 설명 |
|--------|------|
| `Enable(enable)` | 워크스루 모드 활성화 |
| `Avatar(visible)` | 아바타 표시 |
| `MoveAvatarPosition(position)` | 아바타 위치 이동 |
| `Action(state)` | 이동 동작 (ACTION_STATE) |
| `EndAction(state)` | 이동 동작 종료 |

### View.MultiCamera

| 메서드 | 설명 |
|--------|------|
| `Add(option)` | 카메라 추가 |
| `Remove(id)` | 카메라 제거 |
| `Enable(id, enable)` | 카메라 활성화 |
| `SetCanvasColor(id, color)` | 캔버스 색상 |
| `ClearCanvasColor(id)` | 캔버스 색상 초기화 |

### View.Weather (날씨 효과)

| 메서드 | 설명 |
|--------|------|
| `EnableRain(enable)` | 비 효과 |
| `SetRainTemplate(level)` | 비 템플릿 (0~4) |
| `SetRainDrawCount(count)` | 비 입자 수 |
| `EnableSnow(enable)` | 눈 효과 |
| `SetSnowTemplate(level)` | 눈 템플릿 (0~4) |
| `SetSnowDrawCount(count)` | 눈 입자 수 |
| `EnableCloud(enable)` | 구름 효과 |
| `SetCloudTemplate(level)` | 구름 템플릿 (0~5) |
| `SetMistTemplate(level)` | 안개 템플릿 (0~4) |
| `UseViewDistanceEffect(enable, distance)` | 거리 기반 효과 |

---

## 7. Object3D (3D 객체 관리)

### 노드 정보 조회

| 메서드 | 설명 |
|--------|------|
| `FromID(nodeId)` | ID로 노드 정보 조회 |
| `FromOrigin(fileKey, originId)` | Origin ID로 조회 |
| `FromFile(fileKey)` | 파일별 노드 목록 |
| `FromLevel(level)` | 레벨별 노드 목록 |
| `FromFilter(filter)` | 필터로 노드 목록 (OBJECT3D_FILTER) |
| `FromRoot()` | 루트 노드 목록 |
| `FromRootByKey(fileKey)` | 파일키로 루트 노드 |
| `GetNodeNameMap(fileKey)` | 노드 이름 맵 |
| `GetNodeStructure(nodeId, reverse)` | 노드 구조 (부모까지) |
| `GetBoundBox()` | 전체 바운딩박스 |
| `GetBoundBoxByNode(nodes)` | 노드 바운딩박스 |
| `GetBoundBoxByNodeID(nodeIds)` | 노드ID 바운딩박스 |
| `GetOriginBoundBox(nodes)` | 원본 바운딩박스 |
| `GetInnerObjects(bbox, option)` | 바운딩박스 내 객체 |

### 선택

| 메서드 | 설명 |
|--------|------|
| `SelectAll(select)` | 전체 선택/해제 |
| `SelectByNode(nodes, add, event)` | 노드로 선택 |
| `SelectByNodeID(nodeIds, add, event)` | 노드ID로 선택 |
| `SelectByOrigin(fileKeys, originIds, add, event, dispatch)` | Origin ID로 선택 |
| `SelectByFile(fileKey, add, event)` | 파일별 선택 |
| `SelectByType(type)` | 타입별 선택 (SelectionModes) |
| `InvertSelection()` | 선택 반전 |
| `GetSelectedObject3D()` | 선택 객체 조회 |
| `SetSelectionColor(color)` | 선택 색상 설정 |

### 표시/숨김

| 메서드 | 설명 |
|--------|------|
| `ShowAll(visible)` | 전체 표시 |
| `ShowByNode(nodes, visible)` | 노드로 표시 |
| `ShowByNodeID(nodeIds, visible)` | 노드ID로 표시 |
| `ShowByOrigin(fileKeys, originIds, visible)` | Origin ID로 표시 |
| `ShowByFile(fileKey, visible)` | 파일별 표시 |
| `ShowSelectedObject(visible)` | 선택 객체 표시 |
| `HideUnselectedObject()` | 미선택 숨김 |

### Body 관련

| 메서드 | 설명 |
|--------|------|
| `GetBodiesByNode(nodes)` | 노드의 Body 목록 |
| `GetBodiesByNodeID(nodeIds)` | 노드ID의 Body 목록 |
| `GetBodiesByFile(fileKey)` | 파일별 Body |
| `GetBodyIdsByNodeID(nodeIds)` | Body ID 목록 |
| `GetBodyIdsByFile(fileKey)` | 파일별 Body ID |

### Object3D.Color (색상)

| 메서드 | 설명 |
|--------|------|
| `SetColor(nodeIds, color)` | 색상 설정 |
| `Getcolor(nodeIds)` | 색상 조회 |
| `ClearColor(nodeIds)` | 색상 초기화 |
| `ClearAll()` | 전체 색상 초기화 |
| `SetColorByNode(nodes, color)` | 노드로 색상 설정 |
| `SetColorByNodeID(nodeIds, color)` | 노드ID로 색상 |
| `SetColorByBody(bodies, color)` | Body로 색상 |
| `SetColorByBodyID(bodyIds, color)` | Body ID로 색상 |
| `SetColorByOrigin(fileKey, originId, color)` | Origin으로 색상 |
| `SetColorByFile(fileKey, color)` | 파일별 색상 |
| `ClearByBodyID(bodyIds)` | Body ID 색상 초기화 |
| `SetAlpha(nodeIds, alpha)` | 투명도 설정 |
| `ClearAlpha(nodeIds)` | 투명도 초기화 |
| `SetRGB(nodeIds, color)` | RGB 설정 |
| `ClearRGB(nodeIds)` | RGB 초기화 |
| `SetDefaultColor(nodeIds, color)` | 기본 색상 설정 |
| `ClearDefaultColor(nodeIds)` | 기본 색상 초기화 |
| `ClearDefaultColorAll()` | 전체 기본 색상 초기화 |

### Object3D.Transform (변환)

| 메서드 | 설명 |
|--------|------|
| `SetTransform(nodeIds, translate, rotate)` | 이동/회전 변환 |
| `AddTransform(nodeIds, translate, rotate)` | 변환 추가 적용 |
| `SetMoveRotate(nodeIds, translate, rotate)` | 이동/회전 (원본 기준) |
| `AddMoveRotate(nodeIds, translate, rotate)` | 이동/회전 추가 |
| `SetTransformByMatrix(nodeIds, matrix)` | 행렬로 변환 |
| `AddTransformByMatrix(nodeIds, matrix)` | 행렬 변환 추가 |
| `GetObjectTransform(nodeIds)` | 변환 정보 조회 |
| `RestoreTransformAll()` | 전체 변환 복원 |
| `RestoreTransformByNodeID(nodeIds)` | 노드 변환 복원 |
| `RestoreTransformByBodyID(bodyIds)` | Body 변환 복원 |
| `SetEnableHandle(enable)` | 변환 핸들 활성화 |
| `GetEnableHandle()` | 핸들 활성 여부 |
| `OnTransformChangedEvent(callback)` | 변환 변경 이벤트 |

### Object3D.Material (재질)

| 메서드 | 설명 |
|--------|------|
| `Add(name)` | 재질 추가 |
| `Delete(name)` | 재질 삭제 |
| `IsMaterial(name)` | 재질 존재 여부 |
| `SetColor(name, color)` | 재질 색상 |
| `GetColor(name)` | 재질 색상 조회 |
| `SetRoughness(name, value)` | 거칠기 |
| `SetMetallic(name, value)` | 금속성 |
| `SetTexture(name, type, url)` | 텍스처 설정 |
| `DeleteTexture(name, type)` | 텍스처 삭제 |
| `SetShader(name, shader)` | 셰이더 설정 |
| `SetMaterial(nodeIds, name)` | 노드에 재질 적용 |
| `GetMaterial(nodeId)` | 노드 재질 조회 |

### Object3D.UDA (사용자 정의 속성)

| 메서드 | 설명 |
|--------|------|
| `GetKeys()` | UDA 키 목록 |
| `GetValues(key)` | 키별 값 목록 |
| `GetValueByKeyFromNodeId(nodeId, key)` | 노드의 키 값 조회 |
| `GetNodeIDs(key, value)` | 키/값으로 노드 ID |
| `GetBodyIDs(key, value)` | 키/값으로 Body ID |
| `Select(key, value)` | 키/값으로 선택 |
| `FromNodeID(nodeId)` | 노드 UDA 조회 |
| `FromOrigin(fileKey, originId)` | Origin UDA 조회 |
| `AddByNodeID(nodeId, key, value)` | UDA 추가 |
| `DeleteKeyByNodeID(nodeId, key)` | UDA 키 삭제 |
| `DeleteByNodeID(nodeId)` | UDA 전체 삭제 |
| `GetPropertyInfo()` | 속성 맵 조회 |
| `ShowUDADialog(visible)` | UDA 다이얼로그 표시 |

### 이벤트

| 이벤트 | 설명 |
|--------|------|
| `OnObject3DSelected(callback)` | 객체 선택 |
| `OnBoxSelected(callback)` | 박스 선택 |
| `OnObject3DSelectedPostion(callback)` | 선택 위치 |

---

## 8. Review (리뷰 관리)

### 리뷰 공통

| 메서드 | 설명 |
|--------|------|
| `DeleteByID(id)` | ID로 리뷰 삭제 |
| `DeleteAll()` | 전체 삭제 |
| `GetReview(id)` / `GetItem(id)` | 리뷰 조회 |
| `GetReviewByOriginId(originId)` | Origin ID로 조회 |
| `GetAll()` | 전체 리뷰 조회 |
| `GetAllByKind(kind)` | 종류별 조회 |
| `Show(id, visible)` | 표시/숨김 |
| `ShowAll(visible)` | 전체 표시 |
| `ShowByKind(kind, visible)` | 종류별 표시 |
| `Select(id, select)` | 선택 |
| `SelectAll(select)` | 전체 선택 |
| `SelectByKind(kind, select)` | 종류별 선택 |
| `AddByFile(url, callback)` | 파일에서 로드 |
| `ParseJSON(json)` | JSON 파싱 |
| `ExportJSON()` | JSON 내보내기 |
| `DeleteSelectedReview()` | 선택 리뷰 삭제 |
| `GetSelectedReview()` | 선택 리뷰 조회 |

### Review.Measure (측정)

| 메서드 | 설명 |
|--------|------|
| `AddPosition()` | 좌표 측정 |
| `AddDistance()` | 거리 측정 |
| `AddAngle()` | 각도 측정 |
| `AddXAxisDistance()` | X축 거리 |
| `AddYAxisDistance()` | Y축 거리 |
| `AddZAxisDistance()` | Z축 거리 |
| `AddXYAxisDistance()` | XY축 거리 |
| `AddYZAxisDistance()` | YZ축 거리 |
| `AddZXAxisDistance()` | ZX축 거리 |
| `AddSmartAxisDistance()` | 스마트 축 거리 |
| `AddLinkedDistance()` | 링크 거리 |
| `AddLinkedXAxisDistance()` | X축 링크 거리 |
| `AddLinkedYAxisDistance()` | Y축 링크 거리 |
| `AddLinkedZAxisDistance()` | Z축 링크 거리 |
| `AddLinkArea()` | 링크 면적 |
| `AddSurfaceDistance()` | 표면 거리 |
| `AddSurfaceMinDistance()` | 표면 최소 거리 |
| `AddSurfacePointMinDistance()` | 표면-점 최소 거리 |
| `AddObjectMinDistance()` | 객체 최소 거리 |
| `AddOnePointFixedDistance()` | 고정점 거리 |
| `AddHorizontalityDistance()` | 수평 거리 |
| `AddCylinderPlaneDistance()` | 실린더-평면 거리 |
| `AddCylinderCylinderCrossPoint()` | 실린더 교차점 |
| `AddBoundbox()` | 바운딩박스 측정 |
| `AddCircleRadius()` | 원 반지름 |
| `AddCircleDiameter()` | 원 지름 |
| `AddCustomPosition(position)` | 커스텀 좌표 |
| `AddCustomAxisDistance(p1, p2, axis)` | 커스텀 축 거리 |
| `AddCustom3PointAngle(p1, p2, p3)` | 3점 각도 |
| `DeleteAll()` | 전체 삭제 |
| `SetTranslateSubType(type)` | 변환 하위 타입 |

### Review.Note (노트)

| 메서드 | 설명 |
|--------|------|
| `AddNote2D(option)` | 2D 노트 추가 |
| `AddNote3D(option)` | 3D 노트 추가 |
| `AddNoteSurface(option)` | 표면 노트 추가 |
| `NewNote2D()` | 2D 노트 객체 생성 |
| `NewNote3D()` | 3D 노트 객체 생성 |
| `NewNoteSurface()` | 표면 노트 객체 생성 |
| `NewImageNote(image, size)` | 이미지 노트 객체 |
| `AddNote(item, dispatch)` | 노트 등록 |
| `DeleteAll()` | 전체 삭제 |
| `UseEffect(enable)` | 노트 효과 |
| `SetEnableClipping(enable)` | 클리핑 적용 |

### Review.DrawingMarkup (2D 드로잉)

| 메서드 | 설명 |
|--------|------|
| `EnterDrawMode()` | 드로잉 모드 진입 |
| `ExitDrawMode()` | 드로잉 모드 종료 |
| `IsDrawMode()` | 드로잉 모드 여부 |
| `Add(subType)` | 드로잉 추가 (SKETCH_TYPES) |
| `AddRect(start, end, color, thickness, dispatch)` | 사각형 추가 |
| `AddCircle(start, end, color, thickness, dispatch)` | 원 추가 |
| `AddLine(start, end, color, thickness, dispatch)` | 선 추가 |
| `DeleteByID(id)` | 삭제 |

### Review.Snapshot (스냅샷)

| 메서드 | 설명 |
|--------|------|
| `Add(dispatch)` | 스냅샷 추가 (썸네일+카메라+리뷰 저장) |
| `Select(snapshotItem)` | 스냅샷 복원 |
| `New()` | 스냅샷 객체 생성 |

---

## 9. Animation (애니메이션)

VIZWide3D 전용 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `Init()` | 애니메이션 초기화 |
| `Start()` | 재생 시작 |
| `Stop()` | 정지 |
| `Pause()` | 일시정지 |
| `Clear()` | 초기화 |
| `AddAnimationItem(item, ...)` | 애니메이션 아이템 추가 |
| `GetPlayTime()` | 재생 시간 조회 |
| `SetPlayTime(time)` | 재생 시간 설정 |
| `IsAnimationPlay()` | 재생 상태 |
| `SetEventInterval(interval)` | 이벤트 간격 |
| `SetRestoreStatus(status)` | 복원 상태 |
| `SetStartDate(date, format)` | 시작 날짜 |
| `SetDuration(duration)` | 재생 시간 |
| `EnableEvent(enable)` | 이벤트 활성화 |
| `AddNoteAnimation(note)` | 노트 애니메이션 |
| `AddNoteAnimation2DTemplate(...)` | 2D 노트 애니메이션 템플릿 |
| `AddNoteAnimation3DTemplate(...)` | 3D 노트 애니메이션 템플릿 |
| `AddCustomObjectAnimationItem(...)` | 커스텀 객체 애니메이션 |
| `OnChangedPlayTimeEvent(callback)` | 재생 시간 변경 이벤트 |
| `OnChangedFrameEvent(callback)` | 프레임 변경 이벤트 |

---

## 10. Section (단면)

| 메서드 | 설명 |
|--------|------|
| `Create(mode)` | 단면 생성 (CLIPPING_MODES) |
| `Clear()` | 단면 제거 |
| `IsClipping()` | 클리핑 활성 여부 |
| `Inverse()` | 단면 방향 반전 |
| `Show(visible)` | 단면 표시 |
| `ShowPlane(visible)` | 단면 평면 표시 |
| `ShowLine(visible)` | 단면 라인 표시 |
| `GetShow(id)` | 표시 상태 조회 |
| `GetBoxSize(id)` | 박스 크기 조회 |
| `SetBoxSize(id, size)` | 박스 크기 설정 |
| `ChangeColor(color)` | 단면 색상 변경 |
| `ChangeLineColor(color)` | 단면 라인 색상 |
| `ChangeLineTickness(thickness)` | 단면 라인 두께 |
| `OnChangedEvent(callback)` | 단면 변경 이벤트 |

---

## 11. ShapeDrawing (형상 드로잉)

3D 공간에 기본 형상을 배치합니다.

| 메서드 | 설명 |
|--------|------|
| `AddBox(min, max, color)` | 박스 추가 |
| `AddBoxByBox(bbox, color)` | BBox로 박스 추가 |
| `AddCylinder(start, end, radius, color)` | 실린더 추가 |
| `AddSphere(center, radius, color)` | 구 추가 |
| `AddPanel(position, size, normal, up, color)` | 패널 추가 |
| `Delete(uuid)` | 형상 삭제 |
| `Clear()` | 전체 삭제 |
| `Show(uuid, visible)` | 표시/숨김 |
| `Select(uuid, select)` | 선택 |
| `EnableUseSelection(uuid, enable)` | 선택 활성화 |
| `SetEnableClipping(enable)` | 클리핑 적용 |
| `SetPosAndDirection(uuid, pos, dir, up)` | 위치/방향 설정 |
| `NewCustomObject()` | 커스텀 객체 생성 |
| `CreateCylinder(start, end, radius, color)` | 실린더 생성 |
| `CreateBox(center, size, color)` | 박스 생성 |
| `AddObject(obj)` | 객체 등록 |
| `GetObject(uuid)` | 객체 조회 |
| `OnObject3DSelected(callback)` | 선택 이벤트 |

### ShapeDrawing.Color / Material

형상 객체의 색상 및 재질 제어 기능입니다.

---

## 12. Frame (프레임/그리드)

건축/플랜트 모델의 프레임(그리드) 표시 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `OpenUri(uri)` | URI에서 프레임 로드 |
| `OpenString(data)` | 문자열에서 프레임 로드 |
| `Clear()` | 프레임 제거 |
| `HasFrame()` | 프레임 존재 여부 |
| `ElevationLine(visible)` | 입면 라인 표시 |
| `PlanLine(visible)` | 평면 라인 표시 |
| `SectionLine(visible)` | 단면 라인 표시 |
| `ShowNumber(visible)` | 번호 표시 |
| `ShowEvenNumber(visible)` | 짝수 번호 표시 |
| `ShowOddNumber(visible)` | 홀수 번호 표시 |
| `ShowNumberAllStep(visible)` | 전체 스텝 번호 |
| `XYPlane(visible)` | XY 평면 표시 |
| `YZPlane(visible)` | YZ 평면 표시 |
| `ZXPlane(visible)` | ZX 평면 표시 |
| `AddGridLine(axis, position, label)` | 그리드 라인 추가 |
| `AddGridLineCustom(axis, position, label, color)` | 커스텀 그리드 라인 |
| `ShowLevelGrid(visible)` | 레벨 그리드 표시 |
| `ShowCustomLabel(visible)` | 커스텀 라벨 표시 |
| `SetEnableClipping(enable)` | 클리핑 적용 |
| `GetSnapItem(axis, position)` | 스냅 아이템 조회 |
| `GetGridItem(axis)` | 그리드 아이템 조회 |

---

## 13. Disassembly (분해)

어셈블리 분해 기능입니다.

| 메서드 | 설명 |
|--------|------|
| `DisassembleGroup(option)` | 그룹별 분해 |
| `DisassembleSelect(option)` | 선택 분해 |
| `DisassembleAll(option)` | 전체 분해 |
| `AddGroup(name, nodeIds)` | 분해 그룹 추가 |
| `DeleteGroup(name)` | 그룹 삭제 |
| `ClearGroup()` | 전체 그룹 초기화 |
| `RestoreAll()` | 전체 복원 |
| `RestoreGroup(name)` | 그룹 복원 |

---

## 14. GeometryUtility (기하 유틸리티)

| 메서드 | 설명 |
|--------|------|
| `ShowOsnap(enable, kind, color, size)` | Osnap 표시 (전체) |
| `ShowOsnapByOnlyModel(enable, kind, color, size)` | Osnap (모델만) |
| `ShowOsnapByOnlyShapeDrawing(enable, kind, color, size)` | Osnap (ShapeDrawing만) |

---

## 15. Group (그룹)

객체 그룹 관리입니다.

| 메서드 | 설명 |
|--------|------|
| `GroupItem()` | 그룹 아이템 생성 |
| `GetKeys()` | 그룹 키 목록 |
| `GetList()` | 그룹 목록 |
| `Get(key)` | 그룹 조회 |
| `Add(key, bodyIds)` | 그룹 추가 |
| `AddBySelect(key)` | 선택으로 추가 |
| `AddByNode(key, nodeIds)` | 노드로 추가 |
| `Delete(key)` | 그룹 삭제 |
| `SetEffect(key, enable)` | 그룹 효과 |
| `Select(key, select, event)` | 그룹 선택 |
| `Show(key, visible)` | 그룹 표시 |

---

## 16. AnalysisResult (해석 결과)

Abaqus INP/RPT 파일 기반 해석 결과 시각화입니다.

| 메서드 | 설명 |
|--------|------|
| `ImportAbaqusFiles(inpUri, rptUri)` | Abaqus 파일 가져오기 (async) |
| `GetFieldDataKeyList()` | 필드 데이터 키 목록 |
| `ShowAnalysisView(visible)` | 해석 뷰 표시 |
| `IsShowAnalysisView()` | 해석 뷰 표시 여부 |
| `SetFieldData(name)` | 필드 데이터 설정 |
| `SetGradient(enable)` | 그라데이션 설정 |
| `CameraFit()` | 해석 뷰 카메라 맞춤 |
| `ResetView()` | 해석 뷰 카메라 초기화 |
| `ShowPart(name, visible)` | 파트 표시/숨김 |
| `ShowLine(visible)` | 라인 표시 |
| `GetPartNameList()` | 파트 이름 목록 |

---

## 17. Event Handlers (이벤트 핸들러)

### 이벤트 등록 패턴

V2에서는 각 모듈의 `OnXxxEvent(callback)` 메서드로 이벤트를 등록합니다.

```javascript
// 모델 선택 이벤트
vizcore.Object3D.OnObject3DSelected(function(event) {
    console.log(event.data.id);
});

// 로딩 진행률
vizcore.Model.OnStreamProgressChangedEvent(function(e) {
    console.log(e.data.percentage + "%");
});

// 뷰 정보
vizcore.View.OnViewDrawInfoEvent(function(event) {
    console.log(event.data);
});
```

### 이벤트 목록

| 모듈 | 이벤트 메서드 | 설명 |
|------|-------------|------|
| **Model** | `OnModelOpenedEvent` | 모델 로드 완료 |
| | `OnModelClosedEvent` | 모델 닫기 완료 |
| | `OnStreamProgressChangedEvent` | 다운로드 진행률 |
| | `OnStructureCompletedEvent` | 구조 로딩 완료 |
| | `OnPropertyCompletedEvent` | 속성 로딩 완료 |
| | `OnExceptionEvent` | 예외 발생 |
| **Object3D** | `OnObject3DSelected` | 객체 선택 |
| | `OnBoxSelected` | 박스 선택 |
| | `OnObject3DSelectedPostion` | 선택 위치 |
| **View** | `OnViewDefaultMouseDownEvent` | 마우스 다운 |
| | `OnViewDefaultMouseUpEvent` | 마우스 업 |
| | `OnViewDefaultMouseMoveEvent` | 마우스 이동 |
| | `OnViewDefaultMouseWheelEvent` | 마우스 휠 |
| | `OnViewDefaultMouseDoubleClickEvent` | 더블클릭 |
| | `OnViewDefaultKeyUpEvent` | 키보드 키 업 |
| | `OnViewDefaultContextMenuEvent` | 컨텍스트 메뉴 |
| | `OnCameraStateChangedEvent` | 카메라 상태 변경 |
| | `OnViewDrawInfoEvent` | 뷰 드로우 정보 |
| | `OnEmptyMeshBlockEvent` | 빈 메시블록 |
| | `OnSelectedEvent` | 통합 선택 이벤트 |
| **View.Control** | `OnCameraModeChangedEvent` | 카메라 모드 변경 |
| **Review** | `OnReviewChangedEvent` | 리뷰 변경 |
| | `OnSelectedEvent` | 리뷰 선택 |
| | `OnReviewStatusChangedEvent` | 리뷰 상태 변경 |
| **Review.Measure** | `OnSelectedEvent` | 측정 선택 |
| **Review.Note** | `OnSelectedEvent` | 노트 선택 |
| | `OnDeselectedEvent` | 노트 선택 해제 |
| **Review.DrawingMarkup** | `OnSelectedEvent` | 마크업 선택 |
| **Section** | `OnChangedEvent` | 단면 변경 |
| **ShapeDrawing** | `OnObject3DSelected` | 형상 선택 |
| **Object3D.Transform** | `OnTransformChangedEvent` | 변환 변경 |
| **Animation** | `OnChangedPlayTimeEvent` | 재생 시간 변경 |
| | `OnChangedFrameEvent` | 프레임 변경 |

---

## 18. Enum (열거형 상수)

`VIZCore.Enum` 객체로 접근합니다.

### FILE_TYPE

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | -1 | 없음 |
| `VIZWIDE3D` | 0 | VIZWide3D |
| `VIZWEB3D` | 1 | VIZWeb3D |

### RENDER_MODES

> **주의**: V2에서는 숫자가 아닌 **문자열** 값을 사용합니다.

| 상수 | 값 | 설명 |
|------|---|------|
| `Smooth` | `'Smooth'` | 스무스 |
| `Xray` | `'Xray'` | X-ray |
| `WireFrame` | `'WireFrame'` | 와이어프레임 |
| `HiddenLine` | `'HiddenLine'` | 히든라인 |
| `HiddenLineDashed` | `'HiddenLineDashed'` | 히든라인 점선 |
| `Plastic` | `'Plastic'` | 플라스틱 |
| `GrayScale` | `'GrayScale'` | 그레이스케일 |
| `Flat` | `'Flat'` | 플랫 |
| `AnalysisResult` | `'AnalysisResult'` | 해석 결과 |

### PROJECTION_MODES

| 상수 | 값 | 설명 |
|------|---|------|
| `Orthographic` | 0 | 직교 투영 |
| `Perspective` | 1 | 원근 투영 |

### CLIPPING_MODES

| 상수 | 값 | 설명 |
|------|---|------|
| `X` | `'X'` | X축 단면 |
| `Y` | `'Y'` | Y축 단면 |
| `Z` | `'Z'` | Z축 단면 |
| `BOX` | `'Box'` | 박스 단면 |
| `SELECTBOX` | `'SELECTBOX'` | 선택 박스 단면 |

### SELECT_UNIT

| 상수 | 값 | 설명 |
|------|---|------|
| `Body` | 0 | Body 단위 |
| `Part` | 1 | Part 단위 |
| `Assembly` | 2 | Assembly 단위 |
| `Level` | 3 | Level 단위 |

### OBJECT3D_FILTER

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

### ENTITY_TYPES

| 상수 | 값 | 설명 |
|------|---|------|
| `EntUnknown` | 0 | 알 수 없음 |
| `EntFileHeader` | 100 | 파일 헤더 |
| `EntAssembly` | 500 | 어셈블리 |
| `EntPart` | 501 | 파트 |
| `EntBody` | 507 | Body |
| `EntMeshBlock` | 510 | 메시 블록 |
| `EntFolder` | 513 | 폴더 |
| `EntEdgeBlock` | 3000 | 엣지 블록 |

### REVIEW_TYPES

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
| `RK_SKETCH` | 19 | 스케치 |
| `RK_SNAPSHOT` | 36 | 스냅샷 |
| `RK_MEASURE_BOUNDBOX` | 34 | 바운딩박스 측정 |
| `RK_MEASURE_CIRCLE_RADIUS` | 38 | 원 반지름 |
| `RK_MEASURE_CIRCLE_DIAMETER` | 39 | 원 지름 |
| `RK_CUSTOM` | 1000 | 커스텀 |
| `RK_IMAGE_NOTE` | 1001 | 이미지 노트 |

### EVENT_TYPES

계층적 구조로 정의됩니다.

```javascript
VIZCore.Enum.EVENT_TYPES = {
    View: { Init, Load_Completed, Structure_Completed, Property_Completed,
            Alert_EmptyMeshBlock, Load_File_Completed, DrawInfo, Closed },
    Model: { Select, BoxSelect, Select_Position },
    ShapeDrawing: { Select },
    Data: { Selected, MultiSelected, BoxSelected, Deselect_All },
    Progress: { Percentage },
    Control: { Changed },
    Control_Mode: { Changed },
    Keyboard: { Down, Up, Press },
    Mouse: { Down, Up, Move, Wheel, DbClick, ContextMenu },
    Animation: { PlayTime, Frame },
    Review: { Selected: { Note, Measure, MarkUp }, Deselected, Click,
              ImageClick, Changed, StatusChanged },
    Object: { Selected },
    Transform: { Changed },
    Section: { Changed },
    Config: { Changed }
};
```

### UI_TYPE

| 상수 | 값 | 설명 |
|------|---|------|
| `NONE` | -1 | UI 없음 |
| `RIBBONBAR` | 0 | 리본바 |
| `TOOLBAR` | 1 | 툴바 |

### THEME_TYPE

| 상수 | 값 | 설명 |
|------|---|------|
| `LIGHT` | 0 | 밝은 테마 |
| `DARK` | 1 | 어두운 테마 |
| `LIGHT_ORANGE` | 2 | 밝은 오렌지 |
| `DARK_ORANGE` | 3 | 어두운 오렌지 |

### CONTROL_STATE

| 상수 | 값 | 설명 |
|------|---|------|
| `NORMAL` | 0 | 일반 |
| `MARKUP` | 1 | 마크업 |
| `WALKTHROUGH` | 2 | 워크스루 |
| `FLY` | 3 | 비행 |
| `OBJECTTRANSFORM` | 4 | 객체 변환 |
| `SCREENBOX` | 5 | 스크린박스 |

### ACTION_STATE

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

### 기타 열거형

```javascript
LANGUAGE_KEY:           { KOREAN: 0, ENGLISH: 1 }
VISIBLE_UNIT:           { Body: 0, Part: 1 }
TOOLBAR_POS:            { LEFT: 0, TOP: 1, RIGHT: 2, BOTTOM: 3 }
VIEW_MODES:             { PlusX:0, MinusX:1, PlusY:2, MinusY:3, PlusZ:4, MinusZ:5,
                          PlusISO:6, MinusISO:7, CustomView:8, CustomViewMatrix:9, ISORightBackTop:10 }
VIEWCUBE_POSITIONS:     { LEFT_TOP:0, RIGHT_TOP:1, LEFT_BOTTOM:2, RIGHT_BOTTOM:3 }
BackgroundModes:        { COLOR_ONE:0 ~ COLOR_TWO_CORNER:10 }
CameraDirection:        { ISO_PLUS:0 ~ Z_MINUS:7 }
SelectionObject3DTypes: { ALL:0, OPAQUE_OBJECT3D:1, NONE:2, CUSTOMCOLOR_OBJECT3D:3 }
SelectionVisibleMode:   { SHADED:0, BOUNDBOX:1, NONE:2, HIGHLIGHT_SHADED:3, EDGE:4 }
SelectionModes:         { SELECT_ALL:0, INVERT_SELECTION:1, DESELECT_ALL:2 }
SKETCH_TYPES:           { NONE:0, FREE:1, LINE:2, RECT:3, CIRCLE:4, TEXT:5 }
RENDER_PRIORITY:        { DISTANCE:0, LOD:1, SHUFFLE:2 }
AngleFormat:            { RADIAN:0, DEGREE:1 }
MEASURE_UNIT:           { mm:'mm', cm:'cm', m:'m', inch:'inch' }
ACCUMULATION_UNIT:      { UNKNOWN:0, MICROMETERS:1, MILLIMETERS:2, ... MILS:11 }
ANIMATION_PLAY_MODE:    { NONE:0, HIDE_ALL:1, HIDE_TARGET:2, HIDE_END:3 }
LightKind:              { Directional:0, Point:1 }
DOWNLOAD_API:           { Fetch:0, XHR:1, Jquery:2 }
CONFIG_KEY.LOADER.COMPLETEDTIME: { HEADER:0, STRUCTURE:1, PROPERTY:2, MATERIAL:3, MESH:4, VIZWEB3D:5 }
```

---

## 부록: 빠른 참조 예시

### 모델 열기 및 뷰 설정

```javascript
vizcore.Model.OpenHeader("model/plant_wh.vizw", "plant", (e, loadType) => {
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.STRUCTURE) {
        vizcore.View.FitAll();
        vizcore.View.SetProjection(VIZCore.Enum.PROJECTION_MODES.Perspective);
        vizcore.View.SetRenderMode(VIZCore.Enum.RENDER_MODES.Smooth);
    }
});
```

### 객체 선택 및 색상 변경

```javascript
// 선택 이벤트 등록
vizcore.Object3D.OnObject3DSelected(function(event) {
    if (event.data.id !== -1) {
        let nodeIds = [event.data.id];
        vizcore.Object3D.Color.SetColor(nodeIds, new VIZCore.Color(255, 0, 0, 255));
    }
});
```

### 단면 절단

```javascript
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.Z);
vizcore.Section.ChangeColor(new VIZCore.Color(0, 255, 0, 128));
```

### 워크스루

```javascript
vizcore.View.Walkthrough.Enable(true);
vizcore.View.Walkthrough.Avatar(true);
vizcore.View.Walkthrough.Action(VIZCore.Enum.ACTION_STATE.FORWARD);
```

---

> **참고**: 이 문서는 VIZWide3D V2.1.26.128의 개별 소스 파일(Manager 인터페이스)을 분석하여 작성되었습니다. 파라미터의 정확한 타입이나 반환값 등 세부 사항은 SOFTHILLS 공식 문서를 참조하시기 바랍니다.
