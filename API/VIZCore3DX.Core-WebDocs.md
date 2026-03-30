# VIZCore3DX.Core 공식 온라인 문서 통합본

> 출처: https://www.softhills.net/SHDC/VIZCore3DX.Core/0.1.18.5/
> 수집일: 2026-02-17 | 버전: 0.1.18.5 (Beta)
> Copyright: SOFTHILLS Co., Ltd.

---

## 목차

1. [소개](#1-소개)
2. [시작하기](#2-시작하기)
3. [데이터 생애주기](#3-데이터-생애주기)
4. [Core 클래스](#4-core-클래스)
5. [View 클래스](#5-view-클래스)
6. [ViewManager 클래스](#6-viewmanager-클래스)
7. [Camera 클래스](#7-camera-클래스)
8. [Scene 클래스](#8-scene-클래스)
9. [Node 클래스](#9-node-클래스)
10. [Entity 클래스](#10-entity-클래스)
11. [QueryCondition 클래스](#11-querycondition-클래스)
12. [QueryResult 클래스](#12-queryresult-클래스)
13. [SelectionManager 클래스](#13-selectionmanager-클래스)
14. [ShapeManager 클래스](#14-shapemanager-클래스)
15. [SceneTree 클래스](#15-scenetree-클래스)
16. [Markup 네임스페이스](#16-markup-네임스페이스)
17. [NoteManager 클래스](#17-notemanager-클래스)
18. [MeasureManager 클래스](#18-measuremanager-클래스)
19. [SectionManager 클래스](#19-sectionmanager-클래스)
20. [SnapshotManager 클래스](#20-snapshotmanager-클래스)
21. [SettingsManager 클래스](#21-settingsmanager-클래스)
22. [GridManager 클래스](#22-gridmanager-클래스)
23. [SpaceManager 클래스](#23-spacemanager-클래스)
24. [License 네임스페이스](#24-license-네임스페이스)
25. [LocalizationManager 클래스](#25-localizationmanager-클래스)
26. [Settings 네임스페이스 클래스 목록](#26-settings-네임스페이스-클래스-목록)
27. [열거형 전체 목록](#27-열거형-전체-목록)

---

## 1. 소개

VIZCore3DX.Core는 **3D 모델 조회를 위한 .NET 라이브러리**입니다. 현재 Beta(0.1.18.5) 버전이며, 1.0 정식 버전 이전까지 API 변경 가능성이 있습니다.

### 핵심 클래스 관계

```
Core (기반 클래스)
├── SettingsManager     — 설정 관리
├── LocalizationManager — 언어/지역화
├── ViewManager         — 뷰 관리
│   ├── View (메인뷰)
│   │   └── Camera
│   └── SubViews[]
├── Scene               — 장면 전체
│   ├── Entity[]        — 개별 객체(파일 단위)
│   │   └── Node[]      — 3D 모델 구성 단위
│   └── SelectionChanged 이벤트
├── SceneTree           — 트리 가시화
├── SelectionManager    — 선택 관리
├── ShapeManager        — 형상 관리
├── AnimationManager    — 애니메이션
├── InterferenceChecker — 간섭 검사
├── GridManager         — 격자 관리
├── SpaceManager        — 공간 관리
└── Markup
    ├── NoteManager     — 노트
    ├── MeasureManager  — 측정
    ├── SectionManager  — 단면
    ├── SnapshotManager — 스냅샷
    ├── SketchManager   — 스케치
    └── DecalManager    — 데칼
```

---

## 2. 시작하기

### Core 생성 및 초기화 순서

```csharp
// 1. Core 생성
var core = new VIZCore3DX.Core();

// 2. 설정 로드
core.SettingsManager.Load();

// 3. 언어 파일 로드
core.LocalizationManager.Load(languagePath, "ko-KR");

// 4. View 초기화 (WinForms Handle 사용)
core.ViewManager.View.Initialize(panel3D.Handle);

// 5. Application.Idle 이벤트 연결
Application.Idle += (s, e) => core.OnIdle();

// 6. 마우스/키보드 이벤트 연결
panel3D.MouseDown += (s, e) => core.ViewManager.View.OnMouseDown(e);
panel3D.MouseUp += (s, e) => core.ViewManager.View.OnMouseUp(e);
panel3D.MouseMove += (s, e) => core.ViewManager.View.OnMouseMove(e);
panel3D.MouseWheel += (s, e) => core.ViewManager.View.OnMouseWheel(e);
panel3D.MouseDoubleClick += (s, e) => core.ViewManager.View.OnMouseDoubleClick(e);
panel3D.KeyDown += (s, e) => core.ViewManager.View.OnKeyDown(e);

// 7. Paint/Resize 이벤트에 Render 연결
panel3D.Paint += (s, e) => core.ViewManager.View.Render();
panel3D.Resize += (s, e) => core.ViewManager.View.Render();

// 종료 시
core.Dispose();
```

### SceneTree 초기화

```csharp
core.SceneTree.Initialize(panelTree.Handle);
// 마우스/키보드 이벤트 연결
// SetTreeIcon() 으로 노드 타입별 아이콘 설정
```

### 라이선스 인증 (3가지 방식)

```csharp
// File 방식
core.AuthenticateLicenseByFile(ProductCode.VIZCore3DX, licensePath);

// Server 방식 (자동 갱신)
core.AuthenticateLicenseByServer(ProductCode.VIZCore3DX, serverAddress, port);

// Token 방식
core.AuthenticateLicenseByToken(ProductCode.VIZCore3DX, token);
```

> **주의**: Server 방식에서 연결 실패 시 `LicenseServerDisconnected` 이벤트에서 파일 저장 필요

### 모델 파일 열기

```csharp
core.OpenFile(@"C:\Models\sample.vizx");
// 또는 복수 파일
core.OpenFiles(new List<string> { file1, file2 });
```

---

## 3. 데이터 생애주기

VIZCore3DX.Core는 대용량 데이터를 메모리/성능 효율적으로 처리합니다.

### 무효화 가능한 데이터 타입

```
NullifiableBase (추상 클래스)
├── Entity
├── Node
└── QueryResult
```

### 무효화 시점

| 작업 | 무효화 시점 |
|------|------------|
| 노드 추가 | **즉시** 무효화 |
| 노드 삭제 | **파일 저장 시점**에 무효화 |
| 노드 이름 변경 | 무효화 안됨 |
| 색상 변경 | 무효화 안됨 |
| 이동/회전 | 무효화 안됨 |

### 유효성 확인

```csharp
if (node.IsValid) {
    // 안전하게 사용
}

// 무효화 이벤트 감지
core.ObjectNullified += (sender, e) => {
    // 무효화된 데이터 참조 정리
};
```

### 마크업 데이터 (Note, Measure, Section, Snapshot)

- 씬 구조 변경과 무관하게 별도 생애주기 관리
- 각 매니저에서 관리
- 객체 삭제 후 무효화
- `Deleted` 이벤트 핸들러 제공

---

## 4. Core 클래스

`public class Core : IDisposable`

### 속성 (20개)

| 속성 | 타입 | 설명 |
|------|------|------|
| `AnimationManager` | AnimationManager | 애니메이션 관리 |
| `CommandManager` | CommandManager | 명령 관리 |
| `DecalManager` | DecalManager | 데칼 관리 |
| `GridManager` | GridManager | 격자 관리 |
| `InterferenceChecker` | InterferenceChecker | 간섭 검사 |
| `IsFileOpened` | bool | 모델 파일 열림 여부 |
| `IsLicenseAuthenticated` | bool | 라이선스 인증 상태 |
| `LocalizationManager` | LocalizationManager | 지역화 관리 |
| `MeasureManager` | MeasureManager | 측정 관리 |
| `NoteManager` | NoteManager | 노트 관리 |
| `Scene` | Scene | 장면 |
| `SceneTree` | SceneTree | 씬 트리 |
| `SectionManager` | SectionManager | 단면 관리 |
| `SelectionManager` | SelectionManager | 선택 관리 |
| `SettingsManager` | SettingsManager | 설정 관리 |
| `ShapeManager` | ShapeManager | 형상 관리 |
| `SketchManager` | SketchManager | 스케치 관리 |
| `SnapshotManager` | SnapshotManager | 스냅샷 관리 |
| `SpaceManager` | SpaceManager | 공간 관리 |
| `ViewManager` | ViewManager | 뷰 관리 |

### 메서드

**라이선스 인증:**
- `AuthenticateLicenseByFile(ProductCode, string)` — 파일 기반 인증
- `AuthenticateLicenseByServer(ProductCode, string, int)` — 서버 기반 인증
- `AuthenticateLicenseByToken(ProductCode, string)` — 토큰 기반 인증

**파일 조작:**
- `OpenFile(string)` — 단일 모델 파일 열기
- `OpenFiles(IList<string>)` — 복수 모델 파일 열기
- `CloseFile()` — 모델 파일 닫기
- `SaveFile()` — 현재 파일명으로 저장
- `SaveAsFile(string)` — 다른 이름으로 저장
- `GetFilePaths()` — 열린 파일 경로 반환

**마크업:**
- `ExportMarkup(string, bool, bool, bool, bool, bool, bool)` — 마크업 내보내기
- `ImportMarkup(string, bool, bool, bool, bool, bool, bool)` — 마크업 불러오기

**렌더링:**
- `LockRender()` — 모든 View/SceneTree 렌더링 잠금
- `UnlockRender()` — 렌더링 잠금 해제
- `Render()` — 모든 View/SceneTree 갱신
- `OnIdle()` — Idle 이벤트 처리
- `Dispose()` — 모든 관련 객체 폐기

### 이벤트

| 이벤트 | 설명 |
|--------|------|
| `FileOpened` | 모델 파일 열린 후 발생 |
| `FileClosed` | 모델 파일 닫힌 후 발생 |
| `FileSaved` | 모델 파일 저장 후 발생 |
| `LicenseServerDisconnected` | 라이선스 서버 인증 실패 후 발생 |
| `ObjectNullified` | 데이터 무효화 후 발생 |

---

## 5. View 클래스

3D 모델 및 관련 객체(측정, 단면 등)를 가시화합니다.

### 속성 (21개)

| 속성 | 설명 |
|------|------|
| `Camera` | 뷰의 카메라 객체 |
| `ActiveSnapshot` | 현재 활성(복원된) 스냅샷 |
| `RenderingMode` | 렌더링 모드 |
| `EdgeRenderingMode` | 외곽선 렌더링 모드 |
| `RenderScale` | 렌더링 해상도 비율 |
| `OverrideColorAlpha` | 덮어쓰기 색상 |
| `MeasureFilter` | 측정 필터 타입 |
| `NoteFilter` | 노트 필터 타입 |
| `IsNodeFilterEnabled` | 노드 필터 활성 여부 |
| `IsAxisEnabled` | 뷰 축 활성화 |
| `IsEdgeEnabled` | 외곽선 활성화 |
| `IsEnvironmentMapEnabled` | 환경 조명 활성화 |
| `IsGridEnabled` | 격자 활성화 |
| `IsMinimapModeEnabled` | 미니맵 모드 활성화 |
| `IsSectionEnabled` | 단면 활성화 |
| `IsSelectionColorEnabled` | 선택 색상 활성화 |
| `IsSelectionOutlineEnabled` | 선택 외곽선 활성화 |
| `IsShadowEnabled` | 그림자 활성화 |
| `IsSsaoEnabled` | SSAO 활성화 |
| `IsViewCubeEnabled` | 뷰 큐브 활성화 |
| `IsViewToolbarEnabled` | 뷰 툴바 활성화 |

### 메서드

**초기화/렌더링:**
- `Initialize(IntPtr)` — Handle로 뷰 초기화
- `Render()` — 화면 갱신
- `LockRender()` / `UnlockRender()` — 렌더링 잠금/해제
- `StopRender()` — 현재 렌더링 완료 후 후속 렌더링 중지
- `SetRenderSize(Size)` — 뷰 렌더링 크기 설정

**스크린 캡처:**
- `CaptureScreenshot(bool)` — 화면 캡처 → Image 반환
- `CaptureScreenshotArray(bool)` — 화면 캡처 → byte[] 반환

**노드 조회:**
- `GetNode(Point)` — 2D 좌표의 노드 반환
- `GetNodeWithPosition(Point)` — 2D 좌표의 노드 + 글로벌 좌표 반환
- `GetNodes(Rectangle, bool)` — 2D 사각 영역 내 모든 노드 반환

**필터:**
- `SetNodeFilter(IEnumerable<Node>)` — 노드 필터 설정
- `ResetNodeFilter()` — 노드 필터 초기화
- `SetSectionFilter(IEnumerable<Section>)` — 단면 필터 설정
- `ResetSectionFilter()` — 단면 필터 초기화

**배경색:**
- `SetLinearGradientBackgroundColor(IEnumerable<BackgroundColorItem>, Vector2)` — 선형 그라데이션
- `SetRadialGradientBackgroundColor(IEnumerable<BackgroundColorItem>)` — 방사형 그라데이션

**입력 이벤트 전달:**
- `OnMouseDown/Up/Move/Wheel/DoubleClick(MouseEventArgs)`
- `OnKeyDown(KeyEventArgs)`

### 이벤트

- `ContextMenuOpened` — 우클릭 시 컨텍스트 메뉴 표시 필요 시 발생

---

## 6. ViewManager 클래스

### 속성

| 속성 | 설명 |
|------|------|
| `View` | 메인 뷰 인스턴스 |
| `ActiveView` | 현재 활성 뷰 |
| `SubViews` | 서브뷰 목록 |
| `Views` | 모든 뷰 목록 |
| `OpenGLMajorVersion` / `MinorVersion` | OpenGL 버전 |
| `GlslMajorVersion` / `MinorVersion` | GLSL 버전 |

### 메서드

- `CreateSubView()` — 서브뷰 생성
- `DeleteSubView(int)` / `DeleteSubView(View)` — 서브뷰 삭제
- `LockRenderViews()` / `UnlockRenderViews()` — 모든 뷰 렌더링 잠금/해제
- `RenderViews()` — 모든 뷰 갱신
- `StopRenderViews()` — 후속 렌더링 중지
- `SetViewToolbarImage(Bitmap)` — ViewToolbar 이미지 설정

### 이벤트

- `ViewActiveChanged` — 활성뷰 변경 후
- `ViewCreated` / `ViewDeleted` — 뷰 생성/삭제 후
- `ViewRendered` — 뷰 렌더링 후

---

## 7. Camera 클래스

### 속성

| 속성 | 설명 |
|------|------|
| `State` | 카메라 상태 (CameraState) |
| `ProjectionType` | 투영 방식 (Perspective/Orthographic) |
| `UpAxis` | 위 방향 축 |
| `IsCameraLocked` | 카메라 잠금 |
| `IsRotationLocked` | 회전 잠금 |
| `IsTranslationLocked` | 이동 잠금 |
| `IsZoomLocked` | 줌 잠금 |
| `IsPivotEnabled` | 피벗 활성화 |

### 메서드

**초기화:**
- `Initialize()` — 카메라 위치 초기화
- `Initialize(CameraDirection)` — 지정 방향으로 초기화

**카메라 이동:**
- `SetCameraDirection(CameraDirection)` — 카메라 방향 설정
- `SetCameraState(CameraState, TimeSpan)` — 상태 설정 (애니메이션)
- `SetEyePosition(Vector3)` — 눈(카메라) 위치 설정
- `SetPivotPosition(Vector3)` — 피벗 위치 설정

**Fit (전체/부분 보기):**
- `Fit()` — 전체 모델 맞춤
- `Fit(List<Node>, double, double, TimeSpan)` — 노드 맞춤 + 여백/줌/애니메이션
- `Fit(BoundingBox3, TimeSpan)` — 바운딩 박스 맞춤
- `Fit(QueryResult, TimeSpan)` — 질의 결과 맞춤

**Translate (중심 이동):**
- `Translate(List<Node>, TimeSpan)` — 노드 중심으로 이동
- `Translate(QueryResult, TimeSpan)` — 질의 결과 중심으로 이동
- `Translate(Vector3, TimeSpan)` — 월드 좌표로 이동

**좌표 변환:**
- `ToScreenPosition(Vector3)` — 월드 → 화면 좌표 변환
- `ToWorldPosition(Vector3)` — 화면 → 월드 좌표 변환

**줌:**
- `ZoomToRegion(Vector2, Vector2, TimeSpan)` — 화면 영역 확대
- `ZoomToRegionInteractively(TimeSpan)` — 대화형 영역 확대
- `ZoomToRegionNearestDepth(...)` — 최근 깊이 기반 영역 확대

---

## 8. Scene 클래스

장면(가상 세계) 전체를 나타냅니다.

### 속성

- `CompareUtil` — 비교 유틸리티
- `KeyAttributeName` — 키 속성 이름

### 메서드

**질의:**
- `Query(...)` — 7개 오버로드: 식별자, 필터, 조건 등으로 질의
- `QueryAsync()` — 비동기 질의
- `ApplyNodeModifications()` — 노드 수정 항목 일괄 적용

**노드 속성:**
- `GetNodeAttributeCategories()` — 전체 노드 속성 카테고리 목록
- `GetNodeAttributeNames()` / `GetNodeAttributeNames(string)` — 속성 이름 목록
- `GetNodeAttributeValues(string)` / `GetNodeAttributeValues(string, string)` — 속성 값 목록

**노드 기본 특성:**
- `LoadNodeDefaultProperties()` — 기본 특성을 메모리에 로드
- `UnloadNodeDefaultProperties()` — 기본 특성 해제
- `IsNodeDefaultPropertiesLoaded()` — 로드 여부 확인

**기타:**
- `GetBoundingBox()` — 전체 씬 바운딩 박스
- `GetEntity(uint)` — 특정 식별자의 엔티티
- `SelectNodes()` — 노드 선택/해제
- `SetNodesSelectionState()` — 노드 선택 상태 설정

### 이벤트 (10개)

| 이벤트 | 설명 |
|--------|------|
| `SelectionChanged` | 노드 선택 상태 변경 |
| `VisibilityChanged` | 노드 가시성 변경 |
| `ColorChanged` | 노드 색상 변경 |
| `AlphaChanged` | 노드 투명도 변경 |
| `NameChanged` | 노드 이름 변경 |
| `Transformed` | 노드 변환(이동/회전) |
| `Created` | 노드 생성 |
| `Deleted` | 노드 삭제 |
| `QueryCompleted` | 비동기 질의 완료 |
| `QueryProgressChanged` | 비동기 질의 진행률 변경 |

---

## 9. Node 클래스

`public class Node : NullifiableBase, IEquatable<Node>`

3D 모델 구성 단위 (어셈블리, 파트, 바디, 바디셋).

### 속성 (34개)

| 속성 | 설명 |
|------|------|
| `Name` | 이름 (get/set) |
| `Index` | 인덱스 |
| `NodeType` | 노드 타입 (Assembly, Part, Body, BodySet) |
| `Level` | 트리 레벨 |
| `Parent` | 부모 노드 |
| `ParentIndex` | 부모 노드 인덱스 |
| `EntityID` | 소속 엔티티 식별자 |
| `IsLeaf` | 단말 노드 여부 |
| `ChildCount` | 직접 자식 노드 수 |
| `AllChildrenCount` | 모든 자식 노드 수 |
| `IsVisible` | 가시성 (get/set) |
| `IsSelected` | 선택 여부 (get/set) |
| `SelectionState` | 선택 상태 (get/set) |
| `SelectionRollupState` | 롤업 선택 상태 |
| `BoundingBox` | 보이는 영역 |
| `RawBoundingBox` | 원본 영역 |
| `OriginalColor` | 원본 색상 |
| `CustomColor` | 사용자 지정 색상 (set) |
| `CustomAlpha` | 사용자 지정 투명도 (set) |
| `CustomColorAlpha` | 사용자 지정 색상/투명도 (set) |
| `IsCustomColored` | 사용자 지정 색상 활성 여부 |
| `IsCustomAlphaEnabled` | 사용자 지정 투명도 활성 여부 |
| `IsOverrideColorIgnored` | 덮어쓰기 색상 무시 (set) |
| `TransformMatrix` | 변환 행렬 (get/set) |
| `HasMesh` | 메시 형상 존재 여부 |
| `TriangleCount` | 삼각형(메시) 수 |
| `SurfaceArea` | 표면적 |
| `Volume` | 부피 |
| `CenterOfVolume` | 부피 중심 |
| `GeometryProperty` | 기하 특성 |
| `AllChildren*` | 모든 자식의 합계 (TriangleCount, SurfaceArea, Volume, CenterOfVolume, GeometryProperty) |

### 메서드

**자식 노드:**
- `GetChildren()` — 직접 자식 노드 목록
- `GetAllChildren()` — 모든 자식 노드 목록

**질의:**
- `Query(NodeFilter)` — 단순 조건 질의
- `Query(QueryCondition)` — 상세 조건 질의
- `Match(QueryCondition)` — 조건 만족 여부

**속성:**
- `GetAttributes()` — 속성 목록
- `AddAttribute(string category, string name, string value)` — 속성 추가
- `UpdateAttribute(string category, string name, string newCategory, string newName, string newValue)` — 속성 수정
- `RemoveAttribute(string category, string name)` — 속성 삭제
- `RemoveAttributes()` / `RemoveAttributes(string category)` — 전체/카테고리별 삭제

**변환:**
- `Translate(Vector3)` — 이동
- `Rotate(Vector3 axis, Vector3 angle)` — 회전
- `TransformInteractively()` — 대화형 변환
- `ResetTransformMatrix()` — 변환 초기화

**메시:**
- `GetColorTriangleMesh()` — 색상 삼각 메시
- `GetTransformedColorTriangleMesh()` — 변환된 색상 삼각 메시

---

## 10. Entity 클래스

`public class Entity : NullifiableBase`

씬을 구성하는 개별 객체 (3D 모델, 조명, 카메라 등). 파일 단위.

### 속성

- `ID` — 엔티티 식별자
- `FilePath` — 데이터 파일 경로
- `Nodes` — 자식 노드 목록
- `IsEmpty` — 자식 노드 존재 여부
- `TransformMatrix` — 변환 행렬 (get/set)

### 메서드 (26개)

노드 일괄 조작: `SetNodesVisible`, `SelectNodes`, `SetNodesCustomColor`, `SetNodesCustomAlpha`, `SetNodesCustomColorAlpha`, `SetNodesSelectionState`, `SetNodesName`, `TranslateNodes`, `RotateNodes`, `TransformNodes`, `TransformNodesInteractively`, `ResetNodesTransformMatrix`, `ResetTransformMatrix`

속성 관리: `AddNodesAttribute`, `UpdateNodesAttribute`, `RemoveNodesAttribute`, `RemoveNodesAttributes`

질의: `Query(NodeFilter)`, `Query(QueryCondition)`

기본 특성: `LoadNodeDefaultProperties`, `UnloadNodeDefaultProperties`, `IsNodeDefaultPropertiesLoaded`

바운딩: `GetNodesBoundingBox()`, `GetNodesRawBoundingBox()`, `GetNodesName()`

---

## 11. QueryCondition 클래스

질의 조건 설정.

### 속성 (14개)

| 속성 | 설명 |
|------|------|
| `NodeName` | 노드 이름 |
| `IsNodeNameCaseSensitive` | 대소문자 구분 여부 |
| `IsNodeNameRegex` | 정규식 여부 |
| `NodeType` | 노드 타입 조건 |
| `NodeLevel` | 노드 단계(레벨) 조건 |
| `IsVisible` | 가시성 조건 |
| `IsLeaf` | 단말 노드 조건 |
| `SelectionState` | 선택 상태 조건 |
| `BoundingBox` | 영역 범위 조건 |
| `BoundingBoxRelation` | 영역 관계 조건 |
| `IsRawBoundingBox` | RawBoundingBox 기준 여부 |
| `IsOverrideColorIgnored` | 덮어쓰기 색상 무시 조건 |
| `NodeAttributeQueryConditions` | 노드 속성 질의 조건 목록 |
| `NodeAttributeQueryConditionsLogicalOperator` | 속성 조건 논리 연산자 (AND/OR) |

---

## 12. QueryResult 클래스

`public class QueryResult : NullifiableBase`

### 속성

- `Entities` — 결과 Entity 목록
- `NodeCount` — 결과 노드 총 수
- `IsEmpty` — 결과 존재 여부

### 메서드 (21개)

- `Filter(QueryCondition)` — 결과 재필터링
- `DeleteNodes()` — 결과 노드 삭제
- `GetNodesBoundingBox()` / `GetNodesRawBoundingBox()` — 바운딩 박스
- 노드 일괄 조작: `SelectNodes`, `SetNodesVisible`, `SetNodesCustomColor/Alpha/ColorAlpha`, `SetNodesSelectionState`, `SetNodesOverrideColorIgnored`, `TranslateNodes`, `RotateNodes`, `TransformNodes`, `TransformNodesInteractively`, `ResetNodesTransformMatrix`
- 속성 관리: `AddNodesAttribute`, `UpdateNodesAttribute`, `RemoveNodesAttribute`, `RemoveNodesAttributes`

---

## 13. SelectionManager 클래스

### 속성

- `IsFaceSelectionEnabled` — 면 선택 모드 활성화/비활성화

### 메서드

- `SelectAllNodes(bool)` — 모든 노드 선택/해제
- `InvertSelectionAllNodes()` — 선택 반전
- `ActivateBoxSelection(bool, bool)` — 박스 선택 활성화
- `DeactivateBoxSelection()` — 박스 선택 비활성화
- `BeginGeometrySnapPicking()` — 스냅 기반 형상 선택 시작
- `SelectSpatialPosition(bool, bool, bool, bool)` — 3D 위치 선택
- `SelectSpatialSpace(BoundingBox3)` — 3D 공간 선택

### 이벤트

- `SpatialPositionSelectionFinished` — 3D 위치 선택 완료
- `SpatialSpaceSelectionFinished` — 3D 공간 선택 완료

---

## 14. ShapeManager 클래스

### 속성

- `Shapes` — 형상 목록

### 메서드

- `CreateCircleShape(Circle3, int, float, StrokePattern, Color4)` — 원 형상 생성
- `CreateLineSegmentShape(LineSegment3, float, StrokePattern, Color4)` — 선분 생성
- `CreatePointShape(Vector3, float, Color4)` — 점 생성
- `CreatePolylineShape(IEnumerable<Vector3>, float, StrokePattern, Color4)` — 연속선 생성
- `CreateRectangleShape(Rectangle3, float, StrokePattern, Color4)` — 사각형 생성
- `CreateTriangleShape(Triangle3, float, StrokePattern, Color4)` — 삼각형 생성
- `DeleteShapes(IEnumerable<Shape>)` — 형상 삭제

### 이벤트

Created, Deleted, Selected, Deselected, Shown, Hidden

---

## 15. SceneTree 클래스

### 메서드

- `Initialize(IntPtr)` — 씬트리 초기화
- `Render()` — 화면 갱신
- `LockRender()` / `UnlockRender()` — 렌더링 잠금/해제
- `SetRenderSize(Size)` — 렌더링 크기 설정
- `SetFont(string, bool)` — 폰트 설정
- `SetTreeIcon(Bitmap x6)` — 노드 타입별 아이콘 설정 (6개 Bitmap)
- `Expand(Node)` / `Collapse(Node)` / `CollapseAll()` — 노드 펼침/접기
- `EnsureNodeCentered(Node)` — 노드를 트리 중앙으로
- `GetDirectSelectedNodes()` — 선택된 노드 목록
- `GetNode(Point)` — 2D 좌표의 노드
- `CaptureScreenshotArray()` — 화면 캡처 → byte[]
- 입력 이벤트: `OnMouseDown/Up/Move/Wheel`, `OnKeyDown`

### 이벤트

- `ContextMenuOpened` — 우클릭 시 발생
- `Rendered` — 화면 렌더링 후 발생

---

## 16. Markup 네임스페이스

### 클래스 (22개)

| 분류 | 클래스 |
|------|--------|
| **데칼** | Decal, DecalEventArgs, DecalManager |
| **측정** | Measure, MeasureCreationEventArgs, MeasureCustomStyle, MeasureEventArgs, MeasureManager |
| **노트** | Note, NoteCustomStyle, NoteEventArgs, NoteManager, NoteTargetPoint |
| **단면** | Section, SectionEventArgs, SectionFace, SectionManager |
| **스케치** | Sketch, SketchEventArgs, SketchManager |
| **스냅샷** | Snapshot, SnapshotEventArgs, SnapshotManager |

### 열거형 (9개)

DecalType, MeasureAuxiliaryLineType, MeasureType, NoteSymbolType, NoteType, SectionDirection, SectionManipulatorDisplayMode, SectionType, SketchType

---

## 17. NoteManager 클래스

### 메서드

- `CreateSurfaceNote(string, Vector3, NoteTargetPoint)` — 표면 노트 생성
- `CreateSurfaceNoteInteractively(string, NoteSymbolType, string)` — 대화형 표면 노트
- `CreateSurfaceNoteInteractively(NodeType, NoteSymbolType, string)` — NodeType 오버로드
- `CreatePositionNote(string, Vector3)` — 3D 위치 노트 생성
- `CreatePositionNoteInteractively(string)` — 대화형 위치 노트
- `CreateScreenNote(string, float, float)` — 화면 노트 생성
- `CreateScreenNoteInteractively(string)` — 대화형 화면 노트
- `DeleteNotes(IEnumerable<Note>)` — 노트 삭제
- `SetNotesVisible(IEnumerable<Note>, bool)` — 가시성 변경
- `Export(string)` / `Import(string)` — 내보내기/불러오기

### 이벤트 (9개)

Created, Deleted, Moved, SelectionChanged, VisibilityChanged, CustomStyleChanged, Loaded, Closed, Imported

---

## 18. MeasureManager 클래스

### 직접 생성 메서드

- `CreateDistanceMeasure(Vector3, Vector3, Vector3)` — 거리 측정
- `CreateAxisDistanceMeasure(Vector3, Vector3, Vector3)` — 축방향 거리 측정
- `CreatePositionMeasure(Vector3, Vector3)` — 위치 측정
- `CreateAngleMeasure(Vector3, Vector3, Vector3, Vector3)` — 각도 측정

### 대화형 생성 메서드

- `CreatePointPointDistanceMeasureInteractively(MeasureType)` — 두 점 거리
- `CreatePointsDistanceMeasureInteractively(MeasureType)` — 다중 점 거리
- `CreatePointPositionMeasureInteractively()` — 점 위치
- `CreatePointsAngleMeasureInteractively()` — 세 점 각도
- `CreatePlanePlaneDistanceMeasureInteractively()` — 평면 간 거리
- `CreatePlanePlaneAngleMeasureInteractively()` — 평면 간 각도
- `CreatePointPointCustomAxisDistanceMeasureInteractively()` — 사용자 축 방향 거리
- `CreateCylinderPlaneDistanceMeasureInteractively(MeasureType)` — 원통-면 거리
- `CreateObjectObjectDistanceMeasureInteractively()` — 객체 간 거리
- `CreatePointsAreaMeasureInteractively()` — 점 면적
- `CreateDynamicMeasureInteractively()` — 동적 측정

### 관리 메서드

- `DeleteMeasures(IEnumerable<Measure>)` — 삭제
- `SetMeasuresVisible(IEnumerable<Measure>, bool)` — 가시성
- `UpdateMeasureText()` — 측정 문자열 갱신
- `Export(string)` / `Import(string)` — 내보내기/불러오기

### 이벤트 (11개)

Created, Deleted, Moved, SelectionChanged, VisibilityChanged, Converting, SnapChanging, CustomStyleChanged, Loaded, Closed, Imported

---

## 19. SectionManager 클래스

### 메서드

- `CreatePlaneSection(SectionDirection, Vector3)` — 평면 단면 생성
- `CreateBoxSection(SectionDirection, BoundingBox3)` — 박스 단면 생성
- `CreateSection(SectionType)` — 단면 생성
- `DeleteSections(IEnumerable<Section>)` — 삭제
- `EnableSections(IEnumerable<Section>, bool)` — 활성화/비활성화
- `FlipSections(IEnumerable<Section>)` — 뒤집기
- `SetSectionsDirection(IEnumerable<Section>, SectionDirection)` — 방향 변경
- `SetSectionsVisible(IEnumerable<Section>, bool)` — 가시성
- `UpdateRenderingSpace()` — 단면 구역 수정
- `Export(string)` / `Import(string)` — 내보내기/불러오기

### 이벤트 (13개)

Created, Deleted, Moved, Transformed, SelectionChanged, VisibilityChanged, DirectionChanged, EnabledChanged, Flipped, Restored, Loaded, Closed, Imported

---

## 20. SnapshotManager 클래스

### 메서드

- `CreateSnapshot(string, bool)` — 스냅샷 생성
- `CloneSnapshot(Snapshot, string)` — 스냅샷 복제
- `DeleteSnapshots(IEnumerable<Snapshot>)` — 삭제
- `Export(string)` / `Import(string)` — 내보내기/불러오기

### 이벤트 (7개)

Created, Deleted, Updated, Restored, Loaded, Closed, Imported

---

## 21. SettingsManager 클래스

### 하위 설정 속성 (13개)

Cache, Command, Decal, Grid, Interference, Measure, Note, Section, Shape, Sketch, Space, UI, View

### 메서드

- `Load()` / `Load(string)` — 설정 불러오기
- `LoadDefault()` — 기본값으로 초기화
- `Save()` / `Save(string)` — 설정 저장
- `Apply()` — 변경된 설정 적용

---

## 22. GridManager 클래스

### 속성

- `Grids` — 격자 목록
- `IsEmpty` — 격자 존재 여부

### 메서드

- `CreateGrid()` — 격자 생성
- `CreateGridFromAvevaMarineGridFile(string)` — Aveva Marine 격자 파일로 생성
- `CreateGridFromTribonGridFile(string)` — Tribon 격자 파일로 생성
- `DeleteAllGrids()` — 모든 격자 삭제
- `Export(string)` / `Import(string)` — 내보내기/불러오기

### 이벤트

Created, Deleted, Hidden, Shown, Imported

---

## 23. SpaceManager 클래스

### 속성

- `Spaces` — 공간 목록
- `IsManipulatorEnabled` — 조작자 활성화
- `IsNameVisible` — 이름 표시 여부

### 메서드

- `CreateBoxSpace` — 박스 공간 생성
- `DeleteSpace` / `DeleteSpaces` — 공간 삭제
- `SelectSpaceInteractively` — 대화형 공간 선택
- `SelectSpaces` — 다중 공간 선택/해제
- `SetSpacesColor(Color4)` — 공간 색상 설정
- `SetSpacesVisible` — 공간 가시성 설정

### 이벤트

Created, Deleted, Selected, Deselected, ColorChanged, Hidden, Shown, Moved, Closed

---

## 24. License 네임스페이스

### 클래스

- **LicenseAuthenticator** — 라이선스 인증 (사전 테스트용, Core에 인증 정보 미전달)
  - `AuthenticateByFile(ProductCode, string)`
  - `AuthenticateByServer(ProductCode, string, int)`
  - `AuthenticateByToken(ProductCode, string)`
  - Properties: `IsAuthenticated`, `Method`, `Result`
- **LicenseRegistryInfo** — 레지스트리 기반 라이선스 정보

### 열거형

AuthenticationResult, LicenseMethod, ProductCode

---

## 25. LocalizationManager 클래스

- `Load(string path, string cultureName)` — 지역화 파일 불러오기
- `SaveTemplate(string)` — 지역화 템플릿 파일 저장

---

## 26. Settings 네임스페이스 클래스 목록

CacheSettings, CameraSettings, CommandSettings, DecalSettings, GridSettings, InterferenceSettings, MeasureSettings, NoteSettings, ProgressiveRendererSettings, SectionSettings, ShapeSettings, SketchSettings, SpaceSettings, UISettings, ViewCubeSettings, ViewSettings

---

## 27. 열거형 전체 목록

### VIZCore3DX 네임스페이스 (41개)

| 열거형 | 설명 |
|--------|------|
| AnimationActionType | 애니메이션 액션 종류 |
| AnimationCoordinateSystem | 애니메이션 좌표계 |
| AreaUnit | 면적 단위 |
| AxisAnchor | 축방향 기준점 |
| AxisType | 3차원 축 (X, Y, Z) |
| BitmapPixelOrder | 비트맵 픽셀 순서 |
| CameraDirection | 카메라 방향 (Front, Back, Top, Bottom, Left, Right 등) |
| CameraUpAxis | 카메라 위 방향 |
| EdgeRenderingMode | 외곽선 렌더링 방식 |
| EntityFilter | 엔티티 질의 조건 |
| GridLineLabelType | 격자 라인 레이블 형식 |
| GridMarginType | 격자 여유 공간 방식 |
| GridSpaceMode | 격자 구역 방식 |
| HorizontalAlignment | 수평 정렬 |
| InterferenceCheckNodeType | 간섭 검사 기준 노드 유형 |
| InterferenceResultMode | 간섭 결과 표현 방식 |
| InterferenceStatus | 간섭 상태 |
| LengthUnit | 길이 단위 |
| MeasureFilter | 측정 필터 종류 |
| NodeAttributeQueryConditionOperator | 속성 질의 연산자 |
| NodeAttributeQueryConditionsLogicalOperator | 속성 질의 논리 연산자 |
| NodeCompareMethod | 노드 비교 방법 |
| NodeDefaultPropertyType | 기본 특성 종류 |
| NodeFilter | 노드 질의 조건 |
| NodeModificationOperation | 노드 수정 작업 |
| NodeSelectionRollupState | 롤업 선택 상태 |
| NodeSelectionState | 선택 상태 |
| NodeType | 노드 타입 (Assembly, Part, Body, BodySet) |
| NoteFilter | 노트 필터 종류 |
| OperationResult | 작업 결과 |
| OverrideColorModeSelectionColor | 색상 덮어쓰기 모드 선택 색상 |
| ProjectionType | 투영 방식 (Perspective, Orthographic) |
| QueryBoundingBoxRelation | 바운딩 박스 관계 조건 (복수 지정 가능) |
| QueryNodeSelectionState | 선택 상태 조건 (복수 지정 가능) |
| QueryNodeType | 노드 타입 조건 (복수 지정 가능) |
| RenderingMode | 렌더링 모드 |
| ShapeType | 형상 타입 |
| SnapGeometryType | 스냅 형상 종류 |
| SpatialSelectionStatus | 선택 결과 상태 |
| StrokePattern | 선 패턴 |
| TransformCoordinateSystem | 변환 좌표계 |
| TransformManipulatorEventType | 변환 조작자 이벤트 타입 |
| TransformStep | 변환 단계 |
| TransformTarget | 변환 대상 |

### VIZCore3DX.Markup 네임스페이스 (9개)

DecalType, MeasureAuxiliaryLineType, MeasureType, NoteSymbolType, NoteType, SectionDirection, SectionManipulatorDisplayMode, SectionType, SketchType

### VIZCore3DX.License 네임스페이스 (3개)

AuthenticationResult, LicenseMethod, ProductCode
