# VIZWide3D Web Document V2.1.26.128

> **Source:** https://www.softhills.net/SHDC/VIZWide3D/vizwide3d.html
> **Last Updated (Source):** July 2024
> **Generated:** 2026-02-18

---

## Table of Contents

1. [Overview](#1-overview)
2. [Getting Started](#2-getting-started)
3. [Initialization](#3-initialization)
4. [VIZCore (Core API)](#4-vizcore-core-api)
5. [Model](#5-model)
6. [ModelTree](#6-modeltree)
7. [Object3D](#7-object3d)
8. [Color](#8-color)
9. [CustomEdge](#9-customedge)
10. [Find](#10-find)
11. [GeometryProperty](#11-geometryproperty)
12. [Transform](#12-transform)
13. [UDA (User-Defined Attributes)](#13-uda-user-defined-attributes)
14. [View](#14-view)
15. [Control](#15-control)
16. [ViewCube](#16-viewcube)
17. [Section (Clipping)](#17-section-clipping)
18. [ShapeDrawing](#18-shapedrawing)
19. [Measure](#19-measure)
20. [Note](#20-note)
21. [Review](#21-review)
22. [DrawingMarkup](#22-drawingmarkup)
23. [Snapshot](#23-snapshot)
24. [Animation](#24-animation)
25. [ContextMenu](#25-contextmenu)
26. [Disassembly](#26-disassembly)
27. [Frame](#27-frame)
28. [GeometryUtility](#28-geometryutility)
29. [Walkthrough](#29-walkthrough)
30. [Weather](#30-weather)
31. [Xray](#31-xray)
32. [UI Components](#32-ui-components)
33. [Core Data Types](#33-core-data-types)
34. [Enumerations](#34-enumerations)
35. [FAQ](#35-faq)

---

## 1. Overview

VIZWide3D는 브라우저 내에서 대용량 3D 모델을 시각화하고 상호작용하는 웹 애플리케이션 개발 플랫폼이다.

### 주요 특징
- **Client-Side JavaScript 기반**: 별도 설치 없이 HTML5 브라우저에서 3D 시각화
- **WebGL 렌더링**: Geometry 데이터를 클라이언트 브라우저로 전송하여 렌더링
- **VIZW 포맷**: VIZPub으로 변환된 경량 3D 파일(VIZ Web Model) 사용
- **Open API (VIZCore)**: 개발자 제어를 위한 공개 API 제공
- **크로스 플랫폼**: 데스크탑/모바일 주요 HTML5 브라우저 호환
- **서버 독립적**: 서버는 VIZW 스트림 데이터만 전송, 렌더링은 클라이언트에서 수행

### VIZPub (Publisher)
- 웹 서버에 배포되는 독립 실행 파일 (VIZPub Professional 라이선스 필요)
- 다양한 CAD 포맷을 경량 3D 파일(VIZW)로 변환
- 메타데이터 및 미리보기 이미지 추출

---

## 2. Getting Started

### 2.1 JavaScript 구현

**Step 1 - CSS 추가:**
```html
<link rel="stylesheet" href="VIZCore3D/Resource/css/VIZCore.css">
```

**Step 2 - Script 통합:**
```javascript
import { VIZ3DCore, VIZCore } from "./VIZCore3D/lib/VIZCore3D.js";

let view = document.getElementById("view");
let vizcore = new VIZ3DCore(view);

let option = {
    onConfiguration: function () {
        vizcore.Configuration.Default.Path = "./VIZCore3D";
        vizcore.Configuration.Default.WebAssembly.Path = "./VIZCore3D/lib";
    },
    onBefore: function () {
        // 전처리 작업
    },
    onInit: function () {
        let contextMenu = new ContextMenu(view, vizcore);
        // 모델 로딩
        vizcore.Model.OpenHeader("./VIZCore3D/Model/toycar_wh.vizw", "Model_Key");
        // 또는 단일 파일:
        // vizcore.Model.Open("./VIZCore3D/Model/toycar.vizw");
    }
};
vizcore.Init(option);
```

**Step 3 - HTML 구조:**
```html
<body>
    <div id="view"></div>
</body>
```

### 2.2 Vue 프레임워크 설정

1. Vue 프로젝트 생성 후 `src/VIZCore3D` 폴더에 VIZCore3D 복사
2. `public/VIZCore3D` 디렉토리 생성 후 아래 폴더 이동:
   - `lib` (라이브러리)
   - `Model` (샘플 3D 모델)
   - `Resource` (CSS, 에셋)
3. `main.js`에 CSS import:
```javascript
import './VIZCore3D/Resource/css/VIZCore.css';
```
4. `App.vue`의 `mounted` 훅에서 초기화 (모델 경로에 `./public/` prefix 사용)

### 2.3 라이선스 서버 연결
- 기본 포트: **8901**
- `VIZCore3D/Configuration.js` 파일의 `AUTHORITY_PARAMS` 수정:
```javascript
AUTHORITY_PARAMS: {
    Data: 'http://127.0.0.1:8901'
}
```

### 2.4 로컬 실행
- **VSCode Live Server**: 확장 설치 후 `index.html` 우클릭 → "Open with Live Server"
- **Vue Dev Server**: `npm run dev`

---

## 3. Initialization

### 콜백 함수 구조

```javascript
vizcore.Init({
    onConfiguration: function() { /* 환경 설정 */ },
    onBefore: function() { /* 전처리 */ },
    onInit: function() { /* 초기화 완료 후 실행 */ }
});
```

| 콜백 | 용도 |
|------|------|
| `onConfiguration` | 경로 설정 (Path, WebAssembly.Path) — 폴더명 변경 시 반드시 업데이트 |
| `onBefore` | 엔진 실행 전 전처리 작업 |
| `onInit` | ContextMenu 생성, 이벤트 핸들러 등록, 모델 파일 로딩 |

---

## 4. VIZCore (Core API)

> **Access:** `vizcore` (인스턴스)

### Constructor
```javascript
new VIZ3DCore(viewContainer)
```
| Parameter | Type | Description |
|-----------|------|-------------|
| viewContainer | Object | HTML Div 컨테이너 요소 |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| BeginUpdate | `BeginUpdate()` | 3D 화면 렌더링 차단 |
| EndUpdate | `EndUpdate()` | 3D 화면 렌더링 재개 |
| Clear | `Clear()` | VIZCore 요소 초기화 (새 인스턴스 생성 전 호출) |
| Connect | `Connect()` | 라이선스 서버 연결 |
| Disconnect | `Disconnect()` | 라이선스 서버 연결 해제 |
| Draw | `Draw()` | 3D 디스플레이 갱신 |
| Render | `Render()` | 3D 모델 렌더링 실행 |
| Resize | `Resize()` | 3D 디스플레이 크기 업데이트 |
| GetRepeatRender | `GetRepeatRender() → boolean` | 반복 렌더링 설정 반환 |
| SetRepeatRender | `SetRepeatRender(enable)` | 반복 렌더링 설정 (`true`: 연속, `false`: 요청 시) |

```javascript
vizcore.BeginUpdate();
// ... 다수의 변경 작업 ...
vizcore.EndUpdate();
vizcore.Draw();
```

---

## 5. Model

> **Access:** `vizcore.Model`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| Open | `Open(model)` | 단일 VIZW 모델 열기 (URI String) |
| OpenHeader | `OpenHeader(model, key, onLoad)` | 분할된 VIZW 모델 열기 (Header 기반) |
| Add | `Add(models)` | 복수 VIZW 모델 열기 (Array of URIs) |
| AddHeader | `AddHeader(models)` | 복수 분할 VIZW 모델 열기 (Array: {url, key, onload}) |
| Close | `Close()` | 모든 모델 닫기 |
| CloseFile | `CloseFile(fileKeys)` | 특정 모델 닫기 (Array\<String\>) |
| GetBoundBox | `GetBoundBox() → VIZCore.BBox` | 로드된 모델의 바운딩 박스 반환 |
| GetOpenFiles | `GetOpenFiles() → Array` | 열린 파일 키 목록 반환 |

**OpenHeader LoadType:** `HEADER`, `STRUCTURE`, `PROPERTY`, `MESH`

### Events

| Event | Description |
|-------|-------------|
| `OnModelOpenedEvent` | 모델 로딩 완료 |
| `OnStructureCompletedEvent` | 구조 데이터 로딩 완료 |
| `OnPropertyCompletedEvent` | 속성 데이터 로딩 완료 |
| `OnStreamProgressChangedEvent` | 스트리밍 진행률 (total, current, percentage) |
| `OnExceptionEvent` | 로딩 실패 |

```javascript
vizcore.Model.OnStreamProgressChangedEvent(function(event) {
    console.log(event.percentage + "%");
});
vizcore.Model.OpenHeader("./Model/sample_wh.vizw", "MyModel");
```

---

## 6. ModelTree

> **Access:** `vizcore.ModelTree`

| Method | Signature | Description |
|--------|-----------|-------------|
| Show | `Show(visible)` | 모델 트리 표시/숨김 |
| Developer | `Developer(enable)` | 개발자 정보(ID 표시) 토글 |

---

## 7. Object3D

> **Access:** `vizcore.Object3D`

### 7.1 노드 조회

| Method | Signature | Description |
|--------|-----------|-------------|
| FromFile | `FromFile(fileId)` | 파일 ID로 노드 정보 반환 |
| FromFilter | `FromFilter(filter)` | 필터 조건에 맞는 노드 반환 |
| FromID | `FromID(id)` | 특정 노드 ID로 노드 데이터 반환 |
| FromLevel | `FromLevel(level)` | 지정 계층 레벨의 노드 반환 |
| FromOrigin | `FromOrigin(fileId, originId)` | 파일/Origin ID로 노드 반환 |
| FromRoot | `FromRoot()` | 최상위 노드 전체 반환 |
| FromRootByKey | `FromRootByKey(key)` | 모델 Key로 최상위 노드 반환 |
| FromRootByUrl | `FromRootByUrl(url)` | URL로 최상위 노드 반환 |

### 7.2 Body 조회

| Method | Signature | Description |
|--------|-----------|-------------|
| GetBodiesByFile | `GetBodiesByFile(fileKey)` | 파일 하위 Body 반환 |
| GetBodiesByNode | `GetBodiesByNode(nodes)` | 노드 하위 Body 반환 |
| GetBodiesByNodeID | `GetBodiesByNodeID(nodeIds)` | 노드 ID로 Body 반환 |
| GetBodyIdsByFile | `GetBodyIdsByFile(fileKey)` | 파일의 Body ID 반환 |
| GetBodyIdsByNode | `GetBodyIdsByNode(nodes)` | 노드의 Body ID 반환 |
| GetBodyIdsByNodeID | `GetBodyIdsByNodeID(ids)` | 노드 ID로 Body ID 반환 |
| GetBodyIdsByNodeOriginID | `GetBodyIdsByNodeOriginID(fileKey, ids)` | Origin ID로 Body ID 반환 |

### 7.3 바운딩 박스

| Method | Signature | Description |
|--------|-----------|-------------|
| GetBoundBox | `GetBoundBox()` | 전체 모델 바운딩 박스 반환 |
| GetBoundBoxByNode | `GetBoundBoxByNode(nodes)` | 노드의 바운딩 박스 |
| GetBoundBoxByNodeID | `GetBoundBoxByNodeID(nodeIds)` | 노드 ID의 바운딩 박스 |
| GetOriginBoundBox | `GetOriginBoundBox(nodes)` | Origin 바운딩 박스 |
| GetInnerObjects | `GetInnerObjects(bbox, union)` | 바운딩 박스 영역 내 노드 |
| RefreshBBox | `RefreshBBox()` | 전체 바운딩 박스 재계산 |

### 7.4 선택 (Selection)

| Method | Signature | Description |
|--------|-----------|-------------|
| SelectAll | `SelectAll(select)` | 전체 선택/해제 |
| SelectByFile | `SelectByFile(fileIds, selection, append)` | 파일 ID로 선택 |
| SelectByNode | `SelectByNode(nodes, selection, append)` | 노드 객체로 선택 |
| SelectByNodeID | `SelectByNodeID(ids, selection, append)` | 노드 ID로 선택 |
| SelectByOrigin | `SelectByOrigin(fileIds, originIds, selection, append, event)` | Origin ID로 선택 |
| GetSelectedObject3D | `GetSelectedObject3D()` | 선택된 객체 반환 |
| InvertSelection | `InvertSelection()` | 선택 반전 |
| SetSelectionColor | `SetSelectionColor(color)` | 선택 하이라이트 색상 |

### 7.5 가시성 (Visibility)

| Method | Signature | Description |
|--------|-----------|-------------|
| ShowAll | `ShowAll(visible)` | 전체 모델 표시/숨김 |
| ShowByFile | `ShowByFile(fileIds, visible)` | 파일별 가시성 |
| ShowByNode | `ShowByNode(nodes, visible)` | 노드별 가시성 |
| ShowByNodeID | `ShowByNodeID(ids, visible)` | 노드 ID별 가시성 |
| ShowByOrigin | `ShowByOrigin(fileIds, originIds, visible)` | Origin별 가시성 |
| ShowSelectedObject | `ShowSelectedObject(visible)` | 선택 객체 가시성 |
| HideUnselectedObject | `HideUnselectedObject()` | 비선택 객체 숨김 |

### 7.6 View Distance

| Method | Signature | Description |
|--------|-----------|-------------|
| SetViewDistanceBox | `SetViewDistanceBox(fileKey, distance)` | 거리 초과 시 Box 표시 |
| DisableViewDistanceBox | `DisableViewDistanceBox(fileKey)` | 거리 Box 비활성화 |
| SetObjectDisableViewDistanceBBox | `SetObjectDisableViewDistanceBBox(fileKey, originId, disable)` | 특정 객체 제외 |
| SetObjectDisableViewDistanceBBoxByArray | `SetObjectDisableViewDistanceBBoxByArray(fileKey, arrayObjectID, disable)` | 복수 객체 제외 |

### 7.7 캐시

| Method | Signature | Description |
|--------|-----------|-------------|
| LockMeshCache | `LockMeshCache(fileKey)` | 메시 캐시 메모리 우선 |
| UnlockMeshCache | `UnlockMeshCache(fileKey)` | 메시 캐시 우선 해제 |

### 7.8 유틸리티

| Method | Signature | Description |
|--------|-----------|-------------|
| GetNodeStructure | `GetNodeStructure(id, topDown)` | 구조 정보 반환 (TopDown/BottomUp) |

### 7.9 Events

**OnObject3DSelected** — 객체 선택 시 발생
```javascript
// Event Data: id, index, kind, kindStr, parentId, name, level, selection, visible, boundBox
vizcore.Object3D.OnObject3DSelected(function(event) {
    console.log("Selected:", event.name, "ID:", event.id);
});
```

**OnBoxSelected** — 선택 박스로 선택 시 발생 (선택된 객체 ID 배열 반환)

---

## 8. Color

> **Access:** `vizcore.Object3D.Color`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| ClearAll | `ClearAll()` | 전체 색상 초기화 |
| ClearAlpha | `ClearAlpha(ids)` | 투명도 초기화 (Array\<Number\>) |
| ClearByBodyID | `ClearByBodyID(bodyIds)` | Body ID 색상 초기화 |
| ClearColor | `ClearColor(ids)` | 색상+투명도 초기화 |
| ClearDefaultColor | `ClearDefaultColor(ids)` | 기본 색상 초기화 |
| ClearDefaultColorAll | `ClearDefaultColorAll()` | 전체 기본 색상 초기화 |
| ClearRGB | `ClearRGB(ids)` | RGB 색상 초기화 |
| SetAlpha | `SetAlpha(ids, alpha)` | 투명도 설정 (0-255) |
| SetColor | `SetColor(ids, color)` | 색상+투명도 설정 |
| SetColorByBody | `SetColorByBody(bodies, color)` | Body 배열로 색상 설정 |
| SetColorByBodyID | `SetColorByBodyID(bodyIds, color)` | Body ID로 색상 설정 |
| SetColorByFile | `SetColorByFile(fileId, color)` | 파일별 색상 설정 |
| SetColorByNode | `SetColorByNode(nodes, color)` | 노드로 색상 설정 |
| SetColorByNodeID | `SetColorByNodeID(nodeIds, color)` | 노드 ID로 색상 설정 |
| SetColorByOrigin | `SetColorByOrigin(fileIds, originIds, color)` | Origin별 색상 설정 |
| SetDefaultColor | `SetDefaultColor(ids, color)` | 기본 색상 설정 |
| SetRGB | `SetRGB(ids, color)` | RGB 색상 설정 |

```javascript
// 색상 설정 예시
let color = new VIZCore.Color(255, 0, 0, 255); // Red, fully opaque
vizcore.Object3D.Color.SetColorByNodeID([100, 200], color);
```

---

## 9. CustomEdge

> **Access:** `vizcore.Object3D.CustomEdge`

| Method | Signature | Description |
|--------|-----------|-------------|
| ClearAll | `ClearAll()` | 전체 커스텀 엣지 초기화 |
| SetEdge | `SetEdge(ids, edge)` | 엣지 표시 설정 (Array\<Number\>, Boolean) |
| SetEdgeByOrigin | `SetEdgeByOrigin(fileKey, originIds, edge)` | Origin별 엣지 설정 |

---

## 10. Find

> **Access:** `vizcore.Object3D.Find`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetNodeByName | `GetNodeByName(keyword, fullMatch) → Array` | 이름으로 노드 검색 |
| GetNodeByNames | `GetNodeByNames(keyword, fullMatch) → Array` | 복수 이름 검색 (Array) |
| GetNodeMapByNames | `GetNodeMapByNames(keyword, fullMatch, importChild, importChild) → Map` | 노드 맵 반환 |
| QuickSearch | `QuickSearch(keyword, fullMatch) → Array` | 최적화된 빠른 검색 |

```javascript
let nodes = vizcore.Object3D.Find.GetNodeByName("Pipe", false);
```

---

## 11. GeometryProperty

> **Access:** `vizcore.Object3D.GeometryProperty`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetBoundBoxByBody | `GetBoundBoxByBody(bodies) → VIZCore.BBox` | Body의 바운딩 박스 |
| GetBoundBoxByNode | `GetBoundBoxByNode(nodes) → VIZCore.BBox` | 노드의 바운딩 박스 |
| GetBoundBoxByNodeID | `GetBoundBoxByNodeID(ids) → VIZCore.BBox` | 노드 ID의 바운딩 박스 |

---

## 12. Transform

> **Access:** `vizcore.Object3D.Transform`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetEnableHandle | `GetEnableHandle() → boolean` | 핸들 모드 상태 확인 |
| SetEnableHandle | `SetEnableHandle(enable)` | 핸들 모드 활성/비활성 |
| GetObjectTransform | `GetObjectTransform(ids) → Object` | 변환 정보 반환 ({matrix, move, rotate}) |
| SetTransform | `SetTransform(ids, move, rotate)` | 이동/회전 설정 (Vector3) |
| SetTransformByMatrix | `SetTransformByMatrix(ids, transform)` | 매트릭스로 변환 (Node IDs + Matrix4) |
| SetTransformByBodyID | `SetTransformByBodyID(ids, transform)` | Body ID + Matrix4 |
| SetTransformByNode | `SetTransformByNode(nodes, transform)` | Node + Matrix4 |
| TransformByBodyID | `TransformByBodyID(bodyId, move, rotate)` | 단일 Body 상대 변환 |
| RestoreTransformAll | `RestoreTransformAll()` | 전체 변환 초기화 |
| RestoreTransformByBodyID | `RestoreTransformByBodyID(ids)` | Body ID별 초기화 |
| RestoreTransformByNodeID | `RestoreTransformByNodeID(ids)` | Node ID별 초기화 |

---

## 13. UDA (User-Defined Attributes)

> **Access:** `vizcore.Object3D.UDA`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| AddByNodeID | `AddByNodeID(nodeId, key, value)` | 속성 추가 |
| DeleteByNodeID | `DeleteByNodeID(nodeId)` | 노드의 전체 속성 삭제 |
| DeleteKeyByNodeID | `DeleteKeyByNodeID(nodeId, key)` | 특정 키 삭제 |
| FromNodeID | `FromNodeID(nodeId) → Array` | 노드 ID로 속성 조회 |
| FromOrigin | `FromOrigin(fileId, originId) → Array` | Origin으로 속성 조회 |
| GetBodyIDs | `GetBodyIDs(key, value) → Array` | 속성으로 Body ID 조회 |
| GetKeys | `GetKeys() → Array` | 전체 속성 키 반환 |
| GetNodeIDs | `GetNodeIDs(key, value) → Array` | 속성으로 Node ID 조회 |
| GetNodeIDsByValue | `GetNodeIDsByValue(value) → Array` | 값으로 Node ID 조회 |
| GetPropertyInfo | `GetPropertyInfo() → Object` | 전체 속성 정보 ({keyMap, valueMap, keyValueMap}) |
| GetValueByKeyFromNodeId | `GetValueByKeyFromNodeId(id, key) → String` | 키로 값 조회 |
| GetValues | `GetValues(key) → Array` | 키의 전체 값 반환 |
| GetCustomDataItem | `GetCustomDataItem(key, value) → Object` | 커스텀 데이터 아이템 |
| Select | `Select(key, value) → Array` | 속성으로 객체 선택 |
| SetCustomDataByNodeID | `SetCustomDataByNodeID(id, items)` | 휘발성 속성 할당 |
| ShowDataToUDADialog | `ShowDataToUDADialog(nodeId)` | UDA 다이얼로그에 데이터 표시 |
| ShowUDADialog | `ShowUDADialog(visible)` | UDA 다이얼로그 토글 |
| ClearDataToUDADialog | `ClearDataToUDADialog()` | UDA 다이얼로그 데이터 초기화 |

---

## 14. View

> **Access:** `vizcore.View`
> **Note:** 가장 큰 모듈 (150+ methods)

### 14.1 Camera Control

| Method | Signature | Description |
|--------|-----------|-------------|
| BackupCamera | `BackupCamera() → UUID` | 카메라 상태 백업, UUID 반환 |
| RollbackCamera | `RollbackCamera(id)` | 백업에서 카메라 복원 |
| DeleteCameraBackupData | `DeleteCameraBackupData(id)` | 백업 데이터 삭제 |
| GetBackupCameraList | `GetBackupCameraList() → Array` | 전체 백업 목록 |
| GetBackupCameraData | `GetBackupCameraData(id)` | 특정 백업 데이터 조회 |
| GetCameraData | `GetCameraData() → Object` | 현재 카메라 정보 |
| SetCameraData | `SetCameraData(cameraData)` | 카메라 설정 적용 |
| SetCameraDataByMatrix | `SetCameraDataByMatrix(matrix, zoom)` | 매트릭스로 카메라 위치 설정 |
| MoveCamera | `MoveCamera(direction)` | 방향 이동 |

**MoveCamera Directions:** `ISO_PLUS`, `ISO_MINUS`, `X_PLUS`, `X_MINUS`, `Y_PLUS`, `Y_MINUS`, `Z_PLUS`, `Z_MINUS`

### 14.2 Camera Rotation

| Method | Signature | Description |
|--------|-----------|-------------|
| RotateCamera | `RotateCamera(x, y, z, angleFormat)` | 각도로 회전 |
| RotateCameraByMatrix | `RotateCameraByMatrix(matrix)` | 매트릭스로 회전 |
| RotateCameraByVector | `RotateCameraByVector(vector, angleFormat)` | 벡터로 회전 |
| RotateCameraByWorldAxis | `RotateCameraByWorldAxis(axis, vector, angleFormat)` | 월드 축 고정 회전 |

### 14.3 Camera Translation

| Method | Signature | Description |
|--------|-----------|-------------|
| TranslateCameraByMatrix | `TranslateCameraByMatrix(matrix)` | 매트릭스로 이동 |
| TranslateCameraByVector | `TranslateCameraByVector(vector)` | 벡터로 이동 |

### 14.4 Camera Base (초기 설정)

| Method | Signature | Description |
|--------|-----------|-------------|
| SetCameraBaseDirection | `SetCameraBaseDirection(direction)` | 초기 뷰 방향 |
| SetCameraBaseDirectionMatrix | `SetCameraBaseDirectionMatrix(matrix)` | 방향 매트릭스 |
| SetCameraBaseMatrix | `SetCameraBaseMatrix(matrix)` | 전체 초기 카메라 매트릭스 |

### 14.5 Zoom & Focus

| Method | Signature | Description |
|--------|-----------|-------------|
| CameraZoomIn | `CameraZoomIn(ratio)` | 줌 인 (기본 1.0) |
| CameraZoomOut | `CameraZoomOut(ratio)` | 줌 아웃 (기본 1.0) |
| BoxZoomByArea | `BoxZoomByArea(x1, y1, x2, y2)` | 영역 줌 |
| FitAll | `FitAll()` | 전체 모델 화면에 맞춤 |
| FocusByBoundBox | `FocusByBoundBox(boundBox, margin)` | 바운딩 박스에 포커스 |
| FocusObjectByNodeID | `FocusObjectByNodeID(nodeIds, offset, margin)` | 노드에 포커스 |
| FocusPivot | `FocusPivot(world)` | 피벗에 중심 |
| ZoomSelectedObject | `ZoomSelectedObject(offset, margin)` | 선택 객체에 줌 |

### 14.6 Standard Views (26종)

```javascript
vizcore.View.ViewTopPlan();          // 평면 (상단)
vizcore.View.ViewBottomPlan();       // 평면 (하단)
vizcore.View.ViewFrontSection();     // 정면
vizcore.View.ViewBackSection();      // 배면
vizcore.View.ViewLeftElevation();    // 좌측면
vizcore.View.ViewRightElevation();   // 우측면
vizcore.View.ViewISOPlus();          // ISO+
vizcore.View.ViewISOMinus();         // ISO-
// + 18개 추가 코너/사이드 뷰
```

### 14.7 Pivot Control

| Method | Signature | Description |
|--------|-----------|-------------|
| SetPivot | `SetPivot(point)` | 피벗 위치 설정 |
| SetPivotPosition | `SetPivotPosition(position)` | 피벗 포지션 설정 |
| SetPivotVisible | `SetPivotVisible(visible)` | 피벗 가시성 |
| LockPivot | `LockPivot()` | 피벗 잠금 |
| UnlockPivot | `UnlockPivot()` | 피벗 잠금 해제 |
| GetPivotLock | `GetPivotLock()` | 피벗 잠금 상태 |

### 14.8 Lighting

| Method | Signature | Description |
|--------|-----------|-------------|
| GetDirectionalLight | `GetDirectionalLight()` | 방향성 조명 정보 |
| SetLightColor | `SetLightColor(color)` | 조명 색상 |
| SetLightDirection | `SetLightDirection(direction)` | 조명 방향 |
| SetLightTime | `SetLightTime(time)` | 조명 시간대 (6-18) |
| GetLightDirection | `GetLightDirection()` | 현재 조명 방향 |
| SetEnableViewLightRotate | `SetEnableViewLightRotate(enable)` | 뷰 조명 회전 활성화 |
| IsEnableViewLightRotate | `IsEnableViewLightRotate()` | 뷰 조명 회전 상태 |
| SetAmbientColor | `SetAmbientColor(color)` | 주변광 색상 |

### 14.9 Rendering Modes

| Method | Signature | Description |
|--------|-----------|-------------|
| SetRenderMode | `SetRenderMode(mode)` | 렌더링 모드 변경 |
| EnableWireframe | `EnableWireframe(enable)` | 와이어프레임 |
| EnableHiddenLine | `EnableHiddenLine(enable)` | 히든라인 |
| EnableGraySacle | `EnableGraySacle(enable)` | 그레이스케일 |
| EnableSilhouetteEdge | `EnableSilhouetteEdge(enable)` | 실루엣 엣지 |
| EnableSilhouetteEdgeToSelectedObject | `EnableSilhouetteEdgeToSelectedObject(enable)` | 선택 객체 실루엣 |
| EnableSSAO | `EnableSSAO(enable)` | SSAO (Ambient Occlusion) |
| EnableShadow | `EnableShadow(enable)` | 그림자 |
| SetShadowRatio | `SetShadowRatio(ratio)` | 그림자 비율 (0-1) |

**RenderMode 종류:** `Smooth`, `Xray`, `Plastic`, `HiddenLine`, `HiddenLineDashed`, `WireFrame`, `GrayScale`

### 14.10 Visual Effects

| Method | Signature | Description |
|--------|-----------|-------------|
| EnableAnimation | `EnableAnimation(enable)` | 애니메이션 효과 |
| IsAnimation | `IsAnimation()` | 애니메이션 상태 |
| EnableEnvironment | `EnableEnvironment(enable)` | 환경 효과 |
| EnableFog | `EnableFog(enable)` | 안개 효과 |
| SetViewUnderControlMode | `SetViewUnderControlMode(mode)` | 제어 중 표시 모드 |
| GetViewUnderControlMode | `GetViewUnderControlMode()` | 현재 제어 모드 |

**UnderControlMode:** `SHADED`, `BOUNDBOX`

### 14.11 Background

| Method | Signature | Description |
|--------|-----------|-------------|
| SetBackgroundColor | `SetBackgroundColor(color1, color2)` | 배경 색상 (그라디언트) |
| SetBackgroundMode | `SetBackgroundMode(mode)` | 배경 모드 (11가지 그라디언트) |
| SetProjection | `SetProjection(mode)` | 투영 모드 (Perspective/Orthographic) |

### 14.12 Selection Control

| Method | Signature | Description |
|--------|-----------|-------------|
| SetSelectionColor | `SetSelectionColor(color)` | 선택 색상 |
| SetSelectionLineColor | `SetSelectionLineColor(color)` | 선택 라인 색상 |
| SetSelectionUnit | `SetSelectionUnit(unit)` | 선택 단위 (Assembly/Part/Level) |
| SetSelectionLevel | `SetSelectionLevel(level)` | 선택 레벨 |
| SetSelectionObject3DType | `SetSelectionObject3DType(types)` | 선택 대상 타입 |

**SelectionObject3DType:** `ALL`, `OPAQUE_OBJECT3D`, `NONE`, `CUSTOMCOLOR_OBJECT3D`

### 14.13 Edge Customization

| Method | Signature | Description |
|--------|-----------|-------------|
| ShowEdge | `ShowEdge(visible)` | 엣지 표시 |
| IsEdgeVisible | `IsEdgeVisible()` | 엣지 가시성 상태 |
| SetEdgeColor | `SetEdgeColor(color)` | 엣지 색상 |
| SetModelObjectCustomEdgeColor | `SetModelObjectCustomEdgeColor(color)` | 커스텀 엣지 색상 |
| SetModelObjectCustomEdgeThickness | `SetModelObjectCustomEdgeThickness(thickness)` | 엣지 두께 (0.1-2.0) |
| ShowModelObjectCustomEdge | `ShowModelObjectCustomEdge(visible)` | 커스텀 엣지 표시 |

### 14.14 Camera Lock

| Method | Signature | Description |
|--------|-----------|-------------|
| LockCamera | `LockCamera(enable)` | 카메라 잠금 |
| LockZAxis | `LockZAxis(enable)` | Z축 잠금 |
| SetLockCameraUpAngle | `SetLockCameraUpAngle(enable)` | 상향각 잠금 |
| GetLockCameraUpAngle | `GetLockCameraUpAngle()` | 상향각 잠금 상태 |
| SetLockCameraUpAngleMinMax | `SetLockCameraUpAngleMinMax(min, max)` | 상향각 범위 (-90 ~ 90) |

### 14.15 Coordinate Conversion

| Method | Signature | Description |
|--------|-----------|-------------|
| ScreenToWorld | `ScreenToWorld(x, y, z)` | 스크린→월드 좌표 변환 |
| ScreenToWorldByVector3 | `ScreenToWorldByVector3(screen)` | Vector3로 변환 |
| WorldToScreen | `WorldToScreen(x, y, z)` | 월드→스크린 좌표 변환 |
| WorldToScreenByVector3 | `WorldToScreenByVector3(world)` | Vector3로 변환 |
| GetScreen1PixelLength | `GetScreen1PixelLength(pos)` | 1픽셀의 월드 길이 |

### 14.16 Window Management

| Method | Signature | Description |
|--------|-----------|-------------|
| ClearGLWindow | `ClearGLWindow()` | GL 윈도우 초기화 |
| ResetGLWindow | `ResetGLWindow()` | GL 윈도우 리셋 |
| UpdateGLWindow | `UpdateGLWindow(matrix)` | GL 윈도우 업데이트 |
| ResetView | `ResetView()` | 뷰 리셋 |
| Resize | `Resize()` | 크기 조정 |
| Refresh | `Refresh()` | 새로고침 |
| GetCurrentImage | `GetCurrentImage(bIncludeReview)` | 스크린샷 (base64) |
| SetZAxis2Up | `SetZAxis2Up()` | Z축을 위쪽으로 설정 |
| Render | `Render()` | 렌더링 |

### 14.17 View Events

| Event | Description |
|-------|-------------|
| `OnCameraStateChangedEvent(listener)` | 카메라 상태 변경 (Configuration.Event.EnableCameraChanged=true 필요) |
| `OnSelectedEvent(listener)` | 객체 선택 (type/source/info) |
| `OnEmptyMeshBlockEvent(listener)` | 빈 메시 블록 |
| `OnViewDefaultContextMenuEvent(listener)` | 우클릭 컨텍스트 메뉴 |
| `OnViewDefaultMouseDownEvent(listener)` | 마우스 다운 |
| `OnViewDefaultMouseUpEvent(listener)` | 마우스 업 |
| `OnViewDefaultMouseMoveEvent(listener)` | 마우스 이동 |
| `OnViewDefaultMouseDoubleClickEvent(listener)` | 더블클릭 |
| `OnViewDefaultMouseWheelEvent(listener)` | 마우스 휠 |
| `OnViewDefaultKeyUpEvent(listener)` | 키 업 |
| `OnViewDrawInfoEvent(listener)` | 뷰 그리기 정보 |

---

## 15. Control

> **Access:** `vizcore.View.Control`

| Method | Signature | Description |
|--------|-----------|-------------|
| Disable | `Disable(enable)` | 컨트롤 설정 초기화 |
| EnableCameraRotate | `EnableCameraRotate(enable)` | 카메라 회전 토글 |
| EnableClassicRotate | `EnableClassicRotate(enable)` | 궤도 회전 모드 |
| EnableFreeRotate | `EnableFreeRotate(enable)` | 자유 궤도 회전 |
| EnableLimitRotate | `EnableLimitRotate(enable)` | 제한 회전 |
| EnablePan | `EnablePan(enable)` | 패닝 |
| EnablePivotRotate | `EnablePivotRotate(enable)` | Z축 고정 피벗 회전 |
| FixedZoomRatio | `FixedZoomRatio(enable)` | 줌 비율 고정 |
| FixedZoomValue | `FixedZoomValue(value)` | 줌 값 설정 (0.0-1.0) |
| RotateValue | `RotateValue(value)` | 회전 민감도 (0.0-1.0) |

---

## 16. ViewCube

> **Access:** `vizcore.View.ViewCube`

| Method | Signature | Description |
|--------|-----------|-------------|
| IsVisible | `IsVisible() → boolean` | 가시성 확인 |
| Show | `Show(visible)` | 표시/숨김 |
| SetOffset | `SetOffset(offset)` | 간격 설정 (기본: 50) |
| SetPosition | `SetPosition(position, offset)` | 위치 설정 |

**Position:** `LEFT_TOP`, `RIGHT_TOP`, `LEFT_BOTTOM`, `RIGHT_BOTTOM`

---

## 17. Section (Clipping)

> **Access:** `vizcore.Section`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| Create | `Create(clippingType) → Data.ClipItem` | 섹션 생성 |
| Clear | `Clear()` | 전체 섹션 제거 |
| Show | `Show(show)` | 활성 섹션 가시성 |
| SetShow | `SetShow(id, show)` | 특정 섹션 가시성 |
| SetShowPlane | `SetShowPlane(id, show)` | 섹션 평면 가시성 |
| SetShowLine | `SetShowLine(id, show)` | 섹션 엣지 가시성 |
| Inverse | `Inverse()` | 섹션 방향 반전 |
| IsClipping | `IsClipping() → Boolean` | 클리핑 활성 여부 |
| GetClipping | `GetClipping() → clippingId` | 활성 섹션 ID |
| GetBoxSize | `GetBoxSize(id) → VIZCore.BBox` | 섹션 바운딩 박스 |
| SetBoxSize | `SetBoxSize(id, bbox)` | 바운딩 박스 수정 |
| GetShow | `GetShow(id) → boolean` | 섹션 가시성 상태 |

**CLIPPING_MODES:** `X`, `Y`, `Z`, `BOX`, `SELECTBOX`

```javascript
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.X);
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.BOX);
```

### Events

| Event | Description |
|-------|-------------|
| `OnChangedEvent(listener)` | 섹션 변경 시 |

---

## 18. ShapeDrawing

> **Access:** `vizcore.ShapeDrawing`

| Method | Signature | Description |
|--------|-----------|-------------|
| AddBox | `AddBox(v1, v2, color) → Number` | 박스 생성 (min/max Vector3 + Color) |
| AddBoxByBox | `AddBoxByBox(bbox, color) → Number` | BBox로 박스 생성 |
| AddCylinder | `AddCylinder(v1, v2, radius, color) → Number` | 실린더 생성 |
| AddPanel | `AddPanel(center, normal, width, length, color) → Number` | 패널 생성 |
| Clear | `Clear()` | 전체 도형 삭제 |
| Delete | `Delete(itemID)` | 특정 도형 삭제 |
| EnableUseSelection | `EnableUseSelection(itemID, enable)` | 선택 기능 토글 |
| Select | `Select(itemID, selection)` | 선택/해제 |
| Show | `Show(itemID, visible)` | 표시/숨김 |

---

## 19. Measure

> **Access:** `vizcore.Review.Measure`

### 거리 측정

| Method | Description |
|--------|-------------|
| `AddDistance()` | 두 점 거리 |
| `AddXAxisDistance()` | X축 거리 |
| `AddYAxisDistance()` | Y축 거리 |
| `AddZAxisDistance()` | Z축 거리 |
| `AddXYAxisDistance()` | XY축 거리 |
| `AddYZAxisDistance()` | YZ축 거리 |
| `AddZXAxisDistance()` | ZX축 거리 |
| `AddSmartAxisDistance()` | 스마트 축 거리 |
| `AddLinkedDistance()` | 연결 거리 |
| `AddLinkedXAxisDistance()` | X축 연결 거리 |
| `AddLinkedYAxisDistance()` | Y축 연결 거리 |
| `AddLinkedZAxisDistance()` | Z축 연결 거리 |
| `AddOnePointFixedDistance()` | 1점 고정 거리 |
| `AddObjectMinDistance()` | 객체 최소 거리 |
| `AddSurfaceDistance()` | 표면 거리 |
| `AddSurfaceMinDistance()` | 표면 최소 거리 |
| `AddSurfacePointMinDistance()` | 표면-점 최소 거리 |
| `AddCylinderPlaneDistance()` | 실린더-평면 거리 |
| `AddCylinderCylinderCrossPoint()` | 실린더 교차점 |

### 기타 측정

| Method | Description |
|--------|-------------|
| `AddAngle()` | 각도 측정 |
| `AddPosition()` | 위치 측정 |
| `AddBoundbox()` | 바운딩 박스 측정 |
| `AddBoundBoxByPlane()` | 평면 기준 바운딩 박스 |
| `AddLinkArea()` | 링크 영역 |

### 커스텀 측정

| Method | Signature | Description |
|--------|-----------|-------------|
| AddCustomAxisDistance | `AddCustomAxisDistance(axis, pos1, pos2)` | 커스텀 축 거리 (VIZCore.Enum.REVIEW_TYPES) |
| AddCustom3PointAngle | `AddCustom3PointAngle(base, pos1, pos2)` | 3점 각도 (Vector3 x 3) |
| AddCustomPosition | `AddCustomPosition(position)` | 커스텀 위치 (Vector3) |
| GetNodeCenterNearsetSurfacePos | `GetNodeCenterNearsetSurfacePos(nodeIds) → Array` | 중심-표면 최근접 ({result, position, normal}) |

### 관리

| Method | Description |
|--------|-------------|
| `DeleteAll()` | 전체 측정 삭제 |

---

## 20. Note

> **Access:** `vizcore.Review.Note`

### 노트 생성

| Method | Signature | Description |
|--------|-----------|-------------|
| NewNote2D | `NewNote2D() → Object` | 2D 노트 객체 생성 |
| NewNote3D | `NewNote3D() → Object` | 3D 노트 객체 생성 |
| NewNoteSurface | `NewNoteSurface() → Object` | 표면 노트 객체 생성 |
| NewImageNote | `NewImageNote(image, size) → Object` | 이미지 노트 생성 (VIZCore.Vector2 optional) |

### 노트 추가

| Method | Signature | Description |
|--------|-----------|-------------|
| AddNote | `AddNote(note) → String` | 노트 추가, ID 반환 |
| AddNote2D | `AddNote2D(text)` | 2D 노트 추가 (Array\<String\>) |
| AddNote3D | `AddNote3D(text)` | 3D 노트 추가 (Array\<String\>) |
| AddNoteSurface | `AddNoteSurface(text)` | 표면 노트 추가 |

### 노트 삭제

| Method | Signature | Description |
|--------|-----------|-------------|
| DeleteAll | `DeleteAll()` | 전체 삭제 (삭제 후 vizcore.Render() 호출) |
| DeleteByID | `DeleteByID(id)` | ID로 삭제 (Number or Array) |

### 노트 스타일 (GetReview(id).style)

| Property | Description |
|----------|-------------|
| `font.size` | 폰트 크기 |
| `font.color` | 폰트 색상 |
| `border.type` | 테두리 타입 (0=사각형, 1=둥근) |
| `border.color` | 테두리 색상 |
| `background.color` | 배경 색상 |
| `arrow.color` | 화살표 색상 |
| `arrow.size` | 화살표 크기 |
| `line.color` | 라인 색상 |
| `line.thickness` | 라인 두께 |

### Events

| Event | Description |
|-------|-------------|
| `OnSelectedEvent(listener)` | 노트 선택 시 |
| `OnSelectedPositionEvent(listener)` | 노트 위치 선택 시 |

---

## 21. Review

> **Access:** `vizcore.Review`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| GetAll | `GetAll() → Array` | 전체 리뷰 반환 |
| GetAllByKind | `GetAllByKind(reviewKind) → Array` | 타입별 리뷰 반환 |
| GetItem | `GetItem(id) → Data.ReviewItem` | ID로 리뷰 조회 |
| GetReview | `GetReview(id) → Data.ReviewItem` | ID로 리뷰 데이터 |
| GetReviewByOriginId | `GetReviewByOriginId(id) → Data.ReviewItem` | Origin ID로 조회 |
| Select | `Select(id, select)` | 선택 토글 |
| SelectAll | `SelectAll(select)` | 전체 선택/해제 |
| SelectByKind | `SelectByKind(select, reviewKind)` | 타입별 선택 |
| Show | `Show(id, visible)` | 표시/숨김 |
| ShowAll | `ShowAll(visible)` | 전체 표시/숨김 |
| ShowByKind | `ShowByKind(visible, reviewKind)` | 타입별 표시 |
| DeleteAll | `DeleteAll()` | 전체 삭제 |
| DeleteByID | `DeleteByID(id)` | ID로 삭제 (Number or Array) |
| DeleteSelectedReview | `DeleteSelectedReview()` | 선택 리뷰 삭제 |
| ExportJSON | `ExportJSON() → string` | JSON으로 내보내기 |
| SetAlertLocation | `SetAlertLocation(top, left)` | 알림 위치 설정 |

### Configuration
- `vizcore.Configuration.Event.EnableReviewSelectedPosition` — true/false

### Events

| Event | Description |
|-------|-------------|
| `OnReviewChangedEvent(listener)` | 리뷰 데이터 변경 시 |

---

## 22. DrawingMarkup

> **Access:** `vizcore.Review.DrawingMarkup`

| Method | Signature | Description |
|--------|-----------|-------------|
| Add | `Add(kind)` | 마크업 추가 |
| EnterDrawMode | `EnterDrawMode()` | 그리기 모드 진입 |
| ExitDrawMode | `ExitDrawMode()` | 그리기 모드 종료 |
| IsDrawMode | `IsDrawMode() → Boolean` | 그리기 모드 상태 |

**SKETCH_TYPES:** `FREE`, `LINE`, `RECT`, `CIRCLE`

---

## 23. Snapshot

> **Access:** `vizcore.Review.Snapshot`

| Method | Signature | Description |
|--------|-----------|-------------|
| Add | `Add()` | 현재 뷰포트 스냅샷 추가 |
| New | `New()` | 스냅샷 객체 생성 |
| AddItem | `AddItem(item)` | 스냅샷 객체 추가 |
| Select | `Select(id)` | ID로 스냅샷 선택 |

---

## 24. Animation

> **Access:** `vizcore.Animation`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| Init | `Init()` | 애니메이션 시스템 초기화 |
| Start | `Start()` | 재생 시작 |
| Pause | `Pause()` | 일시정지 |
| Stop | `Stop()` | 정지 |
| Clear | `Clear()` | 전체 애니메이션 데이터 삭제 |
| IsAnimationPlay | `IsAnimationPlay() → Boolean` | 재생 상태 확인 |
| GetPlayTime | `GetPlayTime() → Number` | 현재 재생 시간 (ms) |
| SetPlayTime | `SetPlayTime(tick)` | 재생 위치 설정 (ms) |
| SetEventInterval | `SetEventInterval(val)` | 이벤트 간격 (ms) |
| EnableEvent | `EnableEvent(enable)` | 이벤트 생성 토글 |
| SetRestoreStatus | `SetRestoreStatus(enable)` | 재생 후 색상 자동 복원 |
| SetStartDate | `SetStartDate(date, offset)` | 시작 날짜 연동 |
| AddAnimationItem | `AddAnimationItem(ids, startTime, duration, startColor, endColor)` | 색상 전환 애니메이션 |
| AddNoteAnimation | `AddNoteAnimation(key)` | 노트 애니메이션 등록 |
| AddNoteAnimation2DTemplate | `AddNoteAnimation2DTemplate(key, noteId, actionKind, duration, start, end)` | 2D 노트 애니메이션 템플릿 |
| StartNoteAnimation | `StartNoteAnimation()` | 노트 애니메이션 시작 |
| ClearNoteAnimation | `ClearNoteAnimation()` | 노트 애니메이션 삭제 |

### Events

| Event | Description |
|-------|-------------|
| `OnChangedFrameEvent(listener)` | 프레임 변경 시 |
| `OnChangedPlayTimeEvent(listener)` | 재생 시간 변경 시 |

---

## 25. ContextMenu

> **Access:** `new ContextMenu(view, vizcore)`

### Constructor
```javascript
let contextMenu = new ContextMenu(view, vizcore);
```

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| AddContextMenu | `AddContextMenu(item)` | 컨텍스트 메뉴 추가 (Array) |
| GetContextMenuObj | `GetContextMenuObj(id, callback, subButton)` | 메뉴 객체 템플릿 반환 |
| ShowContextMenu | `ShowContextMenu(id, show)` | 메뉴 가시성 토글 |

### ContextMenu Object Properties
- `id` — 메뉴 ID
- `text` — 표시 텍스트
- `callback` — 콜백 함수
- `subContextMenu` — 하위 메뉴

---

## 26. Disassembly

> **Access:** `vizcore.Disassembly`

| Method | Signature | Description |
|--------|-----------|-------------|
| AddGroup | `AddGroup(groupId, ids)` | 그룹 추가 (String, Array\<Number\>) |
| ClearGroup | `ClearGroup()` | 전체 그룹 삭제 |
| DisassembleAll | `DisassembleAll(rate)` | 전체 분해 (기본 1.0) |
| DisassembleGroup | `DisassembleGroup(rate)` | 그룹 분해 |
| DisassembleSelect | `DisassembleSelect(rate)` | 선택 분해 |
| RestoreAll | `RestoreAll()` | 전체 위치 복원 |

---

## 27. Frame

> **Access:** `vizcore.Frame`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| AddGridLine | `AddGridLine(axis, gridId, offset)` | 그리드 라인 추가 |
| AddGridLineCustom | `AddGridLineCustom(axis, gridId, offset, label)` | 커스텀 라벨 그리드 |
| Clear | `Clear()` | 전체 프레임 데이터 초기화 |
| OpenString | `OpenString(str)` | JSON 문자열로 열기 |
| OpenUri | `OpenUri(uri)` | 원격 JSON URL로 열기 |
| HasFrame | `HasFrame() → Boolean` | 프레임 존재 여부 |
| GetGridItem | `GetGridItem(nAxis) → Object` | 그리드 아이템 |
| GetSnapItem | `GetSnapItem(nAxis, point) → Object` | 스냅 아이템 |

### 가시성 제어

| Method | Description |
|--------|-------------|
| `ElevationLine(visible)` | 입면선 |
| `PlanLine(visible)` | 평면선 |
| `SectionLine(visible)` | 단면선 |
| `ShowEvenNumber(visible)` | 짝수 번호 |
| `ShowOddNumber(visible)` | 홀수 번호 |
| `ShowLevelGrid(visible)` | 레벨 그리드 |
| `ShowNumber(visible)` | 번호 |
| `ShowNumberAllStep(visible)` | 전체 스텝 번호 |
| `XYPlane(visible)` | XY 평면 |
| `YZPlane(visible)` | YZ 평면 |
| `ZXPlane(visible)` | ZX 평면 |

### Configuration
- `vizcore.Configuration.Frame.LineColor` — VIZCore.Color

---

## 28. GeometryUtility

> **Access:** `vizcore.GeometryUtility`

| Method | Signature | Description |
|--------|-----------|-------------|
| ShowOsnap | `ShowOsnap(cbCallback, surface, vertex, line)` | 일반 객체 스냅 |
| ShowOsnapByOnlyModel | `ShowOsnapByOnlyModel(cbCallback, surface, vertex, line)` | 모델 전용 스냅 |
| ShowOsnapByOnlyShapeDrawing | `ShowOsnapByOnlyShapeDrawing(cbCallback, surface, vertex, line)` | ShapeDrawing 전용 스냅 |

콜백은 좌표와 법선 벡터를 반환한다.

---

## 29. Walkthrough

> **Access:** `vizcore.View.Walkthrough`

| Method | Signature | Description |
|--------|-----------|-------------|
| Enable | `Enable(enable)` | 워크스루 모드 활성/비활성 |
| Action | `Action(state)` | 이동 시작 |
| EndAction | `EndAction(state)` | 이동 종료 |
| Avatar | `Avatar(enable)` | 아바타 표시 토글 |
| MoveAvatarPosition | `MoveAvatarPosition(pos)` | 아바타 위치 설정 (VIZCore.Vector3) |

**ACTION_STATE:** `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT` 등

```javascript
vizcore.View.Walkthrough.Enable(true);
vizcore.View.Walkthrough.Avatar(true);
vizcore.View.Walkthrough.Action(VIZCore.Enum.ACTION_STATE.FORWARD);
```

---

## 30. Weather

> **Access:** `vizcore.Weather`

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| EnableCloud | `EnableCloud(enable)` | 구름 효과 |
| EnableRain | `EnableRain(enable)` | 비 효과 |
| EnableSnow | `EnableSnow(enable)` | 눈 효과 |
| SetCloudTemplate | `SetCloudTemplate(level)` | 구름 템플릿 (0-4) |
| SetRainTemplate | `SetRainTemplate(level)` | 비 템플릿 (0-4) |
| SetSnowTemplate | `SetSnowTemplate(level)` | 눈 템플릿 (0-4) |
| SetMistTemplate | `SetMistTemplate(level)` | 안개 템플릿 (0-4) |
| SetCloudDrawCount | `SetCloudDrawCount(count)` | 구름 개수 |
| SetRainDrawCount | `SetRainDrawCount(count)` | 비 개수 |
| SetSnowDrawCount | `SetSnowDrawCount(count)` | 눈 개수 |
| SetSnowDrawArea | `SetSnowDrawArea(bbox)` | 눈 영역 |
| GetCloudOpion | `GetCloudOpion() → Object` | 구름 옵션 |
| GetRainOpion | `GetRainOpion() → Object` | 비 옵션 |
| GetSnowOpion | `GetSnowOpion() → Object` | 눈 옵션 |
| SetCloudOpion | `SetCloudOpion(opt)` | 구름 옵션 설정 |
| SetRainOpion | `SetRainOpion(opt)` | 비 옵션 설정 |
| SetSnowOpion | `SetSnowOpion(opt)` | 눈 옵션 설정 |
| SetRepeatRender | `SetRepeatRender(enable)` | 반복 렌더링 |

**Template Level:** 0=없음, 1=약함, 2=보통, 3=강함, 4=매우 강함

---

## 31. Xray

> **Access:** `vizcore.View.Xray`

| Method | Signature | Description |
|--------|-----------|-------------|
| Enable | `Enable(enable)` | Xray 모드 활성/비활성 |
| Select | `Select(ids, selection)` | Xray에서 선택/색상 관리 (Body IDs, Boolean) |
| Clear | `Clear(ids)` | Xray 선택/색상 초기화 (Body IDs) |

```javascript
vizcore.View.Xray.Enable(true);
let nodes = vizcore.Object3D.Find.GetNodeByName('배관', true);
let bodies = vizcore.Object3D.GetBodiesByNode(nodes);
let ids = bodies.map(b => b.bodyId);
vizcore.View.Xray.Select(ids, true);
```

---

## 32. UI Components

### 32.1 UIElement

> **Access:** `vizcore.UIElement`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetObject | `GetObject(objectType)` | UI 객체 반환 (TAB/GROUP/BUTTON) |
| SetType | `SetType(objectType)` | UI 타입 설정 (RIBBONBAR/TOOLBAR/NONE) |
| SetMode | `SetMode(objectType)` | UI 모드 (LIGHT/DARK/LIGHT_ORANGE/DARK_ORANGE) |

**UI Object Properties:**
- `id`, `text`, `icon.normal`, `icon.check`
- `event.click`, `style.type` (NORMAL/CHECK), `style.size` (LARGE/SMALL)
- `status.visible`, `status.enable`, `status.check`
- `groups`, `buttons`, `subButtons`

### 32.2 Ribbonbar

> **Access:** `vizcore.UIElement.Ribbonbar`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetRibbonbar | `GetRibbonbar()` | 리본바 객체 |
| Show | `Show(visible)` | 표시/숨김 |
| ExpandRibbon | `ExpandRibbon(expand)` | 확장/축소 |
| GetMenu | `GetMenu() → Array` | 메뉴 목록 |
| GetMenuById | `GetMenuById(objectId)` | ID로 메뉴 조회 |
| AddInsertTab | `AddInsertTab(object)` | 탭 삽입 |
| Add | `Add(type, object, parentId)` | 요소 추가 |
| Edit | `Edit(type, object, parentId)` | 요소 편집 |
| Delete | `Delete(type, objectId)` | 요소 삭제 |
| SelectTab | `SelectTab(id)` | 탭 선택 |
| SetCheckButton | `SetCheckButton(id, check)` | 체크 버튼 |
| SetCheckButtons | `SetCheckButtons(ids, check)` | 복수 체크 |
| SetVisibleTab | `SetVisibleTab(id, visible)` | 탭 가시성 |
| SetEnableTab | `SetEnableTab(id, enable)` | 탭 활성화 |
| SetVisibleGroup | `SetVisibleGroup(id, visible)` | 그룹 가시성 |
| SetVisibleButton | `SetVisibleButton(id, visible)` | 버튼 가시성 |
| SetEnableButton | `SetEnableButton(id, enable)` | 버튼 활성화 |

**OBJECT_TYPE:** `TAB`, `GROUP`, `BUTTON`

### 32.3 Toolbar

> **Access:** `vizcore.UIElement.Toolbar`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetToolbar | `GetToolbar()` | 툴바 객체 |
| Show | `Show(visible)` | 표시/숨김 |
| SetPosition | `SetPosition(position)` | 위치 (TOP/BOTTOM/LEFT/RIGHT) |
| GetMenu | `GetMenu() → Array` | 메뉴 목록 |
| GetMenuById | `GetMenuById(id)` | ID로 메뉴 |
| SetMenu | `SetMenu(objects)` | 메뉴 설정 |
| UpdateMenu | `UpdateMenu(objects)` | 메뉴 업데이트 |
| Add | `Add(objects)` | 버튼 추가 |
| AddSub | `AddSub(parentID, childInfo, position)` | 서브 버튼 추가 |
| SetCheckButton | `SetCheckButton(id, check)` | 체크 버튼 |
| SetCheckButtons | `SetCheckButtons(ids, check)` | 복수 체크 |
| SetCheckButtonImg | `SetCheckButtonImg(id, check)` | 체크 이미지 |
| SetVisibleButton | `SetVisibleButton(id, visible)` | 버튼 가시성 |
| SetEnableButton | `SetEnableButton(id, enable)` | 버튼 활성화 |

### 32.4 Statusbar

> **Access:** `vizcore.UIElement.Statusbar`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetStatusbar | `GetStatusbar() → Object` | 상태바 객체 |
| Show | `Show(visible)` | 표시/숨김 |
| SetMessage | `SetMessage(text, bool, type)` | 메시지 표시 |

**STATUS_TYPE:** `NORMAL`, `INFO`, `WARNING`

### 32.5 Message

> **Access:** `vizcore.Message`

| Method | Signature | Description |
|--------|-----------|-------------|
| GetMessage | `GetMessage()` | 메시지 핸들러 |
| GetObject | `GetObject()` | 메시지 객체 생성 |
| Show | `Show(item)` | 메시지 표시 |
| Clear | `Clear(id)` | 특정 메시지 삭제 |
| ClearAll | `ClearAll()` | 전체 메시지 삭제 |
| UpdateText | `UpdateText(id, text)` | 텍스트 업데이트 |
| Update | `Update(id, item)` | 전체 업데이트 |

**Message Object Properties:** `id`, `text`, `pos.top`, `pos.left`, `font.size`, `font.color`

### 32.6 Panel

> **Access:** `new Panel(element)`

| Method | Signature | Description |
|--------|-----------|-------------|
| Show | `Show(visible)` | 패널 표시/숨김 |
| SetSize | `SetSize(width, height)` | 크기 설정 |
| SetLocationLeft | `SetLocationLeft(offset)` | 좌측 위치 |
| SetLocationTop | `SetLocationTop(offset)` | 상단 위치 |
| EnableResize | `EnableResize(bool)` | 리사이즈 활성화 |
| SetContent | `SetContent(element)` | 콘텐츠 설정 (HTML Element) |
| SetHeaderContent | `SetHeaderContent(element)` | 헤더 콘텐츠 |
| SetTitleText | `SetTitleText(text)` | 타이틀 텍스트 |
| SetTitleBackgroundColor | `SetTitleBackgroundColor(color)` | 타이틀 배경색 |
| SetTitleTextColor | `SetTitleTextColor(color)` | 타이틀 텍스트 색 |
| SetContentBackgroundColor | `SetContentBackgroundColor(color)` | 콘텐츠 배경색 |
| SetBorderColor | `SetBorderColor(color)` | 테두리 색상 |
| SetBorderColorFromRGBA | `SetBorderColorFromRGBA(R, G, B, A)` | RGBA 테두리 색상 |
| SetTitleBackgroundColorFormRGBA | `SetTitleBackgroundColorFormRGBA(R, G, B, A)` | RGBA 타이틀 배경 |
| SetTitleTextColorFormRGBA | `SetTitleTextColorFormRGBA(R, G, B, A)` | RGBA 타이틀 텍스트 |
| SetContentBackgroundColorFormRGBA | `SetContentBackgroundColorFormRGBA(R, G, B, A)` | RGBA 콘텐츠 배경 |

**Events:**
| Event | Description |
|-------|-------------|
| `OnCloseButtonEvent(cbClose)` | 닫기 버튼 클릭 시 |
| `OnResizeEvent(cbResize)` | 리사이즈 시 |

### 32.7 Player

> **Access:** `new Player(element, view, VIZCore)`

| Method | Signature | Description |
|--------|-----------|-------------|
| Show | `Show(visible)` | 플레이어 표시/숨김 |
| ShowPlayTime | `ShowPlayTime(visible)` | 재생 날짜 표시 토글 |

---

## 33. Core Data Types

| Type | Description | Properties |
|------|-------------|------------|
| `VIZCore.Vector2` | 2D 좌표 | x, y |
| `VIZCore.Vector3` | 3D 좌표 | x, y, z |
| `VIZCore.Matrix4` | 4x4 변환 매트릭스 | — |
| `VIZCore.Color` | RGBA 색상 (0-255) | R, G, B, A |
| `VIZCore.BBox` | 바운딩 박스 | min, max (Vector3), update() |
| `Data.ReviewItem` | 리뷰 데이터 객체 | — |
| `Data.ClipItem` | 클리핑/섹션 데이터 | id |
| `Data.UUIDv4` | UUID 식별자 | — |
| `Data.LightItem` | 조명 데이터 | — |
| `BackupCameraData` | 카메라 백업 데이터 | — |
| `CameraData` | 카메라 상태 정보 | — |

### 생성 예시
```javascript
// Color
let color = new VIZCore.Color(255, 0, 0, 255);  // Red

// Vector3
let pos = new VIZCore.Vector3(100, 200, 300);

// BBox
let bbox = new VIZCore.BBox();
bbox.min.set(-10, -10, -10);
bbox.max.set(10, 10, 10);
bbox.update();
```

---

## 34. Enumerations

### VIZCore.Enum

| Enum | Values | Usage |
|------|--------|-------|
| `CLIPPING_MODES` | X, Y, Z, BOX, SELECTBOX | Section.Create() |
| `SKETCH_TYPES` | FREE, LINE, RECT, CIRCLE | DrawingMarkup.Add() |
| `REVIEW_TYPES` | (다양한 리뷰 타입) | Review, Measure |
| `ACTION_STATE` | FORWARD, BACKWARD, LEFT, RIGHT, ... | Walkthrough.Action() |
| `Axis` | X, Y, Z | Frame.AddGridLine() |

### RenderMode Values
`Smooth`, `Xray`, `Plastic`, `HiddenLine`, `HiddenLineDashed`, `WireFrame`, `GrayScale`

### Selection Units
`Assembly`, `Part`, `Level`

### SelectionObject3DType
`ALL`, `OPAQUE_OBJECT3D`, `NONE`, `CUSTOMCOLOR_OBJECT3D`

### BackgroundMode
11가지 그라디언트 모드 지원

### Projection Mode
`Perspective`, `Orthographic`

### ViewCube Position
`LEFT_TOP`, `RIGHT_TOP`, `LEFT_BOTTOM`, `RIGHT_BOTTOM`

### ViewUnderControlMode
`SHADED`, `BOUNDBOX`

### Toolbar Position
`TOP`, `BOTTOM`, `LEFT`, `RIGHT`

### UIElement Type
`RIBBONBAR`, `TOOLBAR`, `NONE`

### UIElement Mode
`LIGHT`, `DARK`, `LIGHT_ORANGE`, `DARK_ORANGE`

### STATUS_TYPE
`NORMAL`, `INFO`, `WARNING`

---

## 35. FAQ

**Q1: 시작하려면 어떻게 해야 하나요?**
A: Getting Started 가이드를 참조하세요.

**Q2: 홈페이지에 배포하려면?**
A: IIS 서버 배포를 위한 Publishing Guide를 참고하세요.

**Q3: 초록색 창이 나타나고 3D 모델이 안 보여요!**
A: 라이선스 서버 미연결 시 발생. Getting Started의 라이선스 서버 연결 방법을 확인하세요.

**Q4: 노트를 만들려면?**
A: Note API 문서와 GitHub 리포지토리의 `index_note.html` 코드 예제를 확인하세요.

**Q5: 모델이 안 나타나고 F12 개발자 도구에 wasm 오류가 표시됩니다.**
A: wasm 오류 트러블슈팅 문서를 참조하세요.

**Q6: React/Vue/Angular에서 VIZCore3D 폴더 위치는?**
A: Getting Started의 Vue 설정 가이드를 참조하세요.

**Q7: VIZCore3D는 서버 성능에 영향을 받나요?**
A: 아닙니다. VIZCore3D는 클라이언트 브라우저에서 실행되는 JavaScript 라이브러리입니다. 서버는 경량 VIZW 스트림 데이터만 전송합니다.

**Q8: 모델 선택 시 반환되는 ID 정보로 무엇을 할 수 있나요?**
A: Object3D 선택 이벤트와 VIZCore3D API를 통해 모델 조회 및 형상 제어가 가능합니다.

**Q9: 모델 ID는 항상 동일한가요?**
A: 단일 VIZW 파일은 일관된 ID를 유지합니다. 분할된 VIZW 파일은 로딩 순서/수량에 따라 달라질 수 있으므로 개발 시 ID 가변성을 고려해야 합니다.

---

## API Access Path Quick Reference

| Module | Access Path |
|--------|-------------|
| VIZCore | `vizcore` |
| Model | `vizcore.Model` |
| ModelTree | `vizcore.ModelTree` |
| Object3D | `vizcore.Object3D` |
| Color | `vizcore.Object3D.Color` |
| CustomEdge | `vizcore.Object3D.CustomEdge` |
| Find | `vizcore.Object3D.Find` |
| GeometryProperty | `vizcore.Object3D.GeometryProperty` |
| Transform | `vizcore.Object3D.Transform` |
| UDA | `vizcore.Object3D.UDA` |
| View | `vizcore.View` |
| Control | `vizcore.View.Control` |
| ViewCube | `vizcore.View.ViewCube` |
| Walkthrough | `vizcore.View.Walkthrough` |
| Xray | `vizcore.View.Xray` |
| Section | `vizcore.Section` |
| ShapeDrawing | `vizcore.ShapeDrawing` |
| Review | `vizcore.Review` |
| Measure | `vizcore.Review.Measure` |
| Note | `vizcore.Review.Note` |
| DrawingMarkup | `vizcore.Review.DrawingMarkup` |
| Snapshot | `vizcore.Review.Snapshot` |
| Animation | `vizcore.Animation` |
| Disassembly | `vizcore.Disassembly` |
| Frame | `vizcore.Frame` |
| GeometryUtility | `vizcore.GeometryUtility` |
| Weather | `vizcore.Weather` |
| UIElement | `vizcore.UIElement` |
| Message | `vizcore.Message` |
| ContextMenu | `new ContextMenu(view, vizcore)` |
| Panel | `new Panel(element)` |
| Player | `new Player(element, view, VIZCore)` |

---

## Documentation Navigation Order

Getting Started → Initialization → VIZCore → Animation → ContextMenu → Disassembly → Frame → GeometryUtility → Model → ModelTree → Object3D → Color → CustomEdge → Find → GeometryProperty → Transform → UDA → Panel → Player → Review → DrawingMarkup → Measure → Note → Snapshot → UIElement → Ribbonbar → Toolbar → Statusbar → Message → Section → ShapeDrawing → View → Control → ViewCube → Walkthrough → Weather → Xray → FAQ
