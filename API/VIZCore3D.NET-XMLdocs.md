# VIZCore3D.NET XML Documentation Supplement

> VIZCore3D.NET.xml(9,390 멤버) 에서 핵심 API 설명 추출 (2026-02-17)
> 기존 `VIZCore3D.NET-API.md`(리플렉션 기반)와 함께 사용

---

## ModelManager (196 멤버)

### 타입/열거형

| 이름 | 설명 |
|------|------|
| `ModelManager` | VIZCore3D.NET Model Manager |
| `FileVersion` | VIZ File Version (V203, V204, V208, V303, V304) |
| `SimplifiedUnit` | Simplified Mesh Unit (TRIANGLE_MESH, TRIANGLE_SET_MESH) |
| `ExcludeHiddenObjects` | 숨김 객체 제외 옵션 (NONE, EXPORT_HIDDEN, EXPORT_VISIBLE) |

### 이벤트

| 이벤트 | 설명 |
|--------|------|
| `OnModelOpenedEvent` | 모델 열기 이벤트 |
| `OnModelClosedEvent` | 모델 닫기 이벤트 |
| `OnModelProgressChangedEvent` | Model Load Progress Changed Event |
| `OnStreamProgressChangedEvent` | Stream Progress Changed Event Handler |

### 주요 속성

| 속성 | 설명 |
|------|------|
| `OpenFilter` | Open Filter |
| `AddFilter` | Add Filter |
| `SaveFilterVIZ` | VIZ 파일 저장 필터 |
| `SaveFilterVIZXML` | VIZXML 파일 저장 필터 |
| `ExportFilter` | Export Filter |
| `EnableBody` | Body 노드 사용 여부 |
| `Security` | Model Security 관리 |
| `SpaceSearch` | Space Search |
| `Models` | Model Data |
| `Count` | 조회중인 모델 파일의 개수 |
| `Files` | 조회중인 모델의 파일 목록(경로 + 파일 이름) |
| `OpenMergeStructureMode` | 모델 열기 시 노드 병합 옵션. 모델 열기 전에 설정 필요 |
| `LoadEdgeData` | 모델 열기 시 Edge 데이터 로딩 여부. 모델 열기 전에 설정 필요 |
| `GenerateEdgeData` | 모델 열기 시 Edge 데이터 생성 여부. 모델 열기 전에 설정 필요 |
| `EnableUndoRedo` | Undo / Redo (비활성화 기본, False) |
| `MeshCount` | 로딩된 대상의 Mesh Count 반환. 로딩 전이면 -1 반환 |
| `BoundBox` | 모델의 전체 Bound Box 반환 |
| `ModelDataChanged` | 모델 데이터 변경 여부 |
| `AllowDuplicateModel` | 모델 중복 허용 여부 |
| `BodyToPart` | Body To Part 변환 옵션: Body 형식으로 모델링된 CAD 데이터 변환 시 Body 단위로 Part 노드를 자동 생성 (기본값 False) |

### 모델 열기/닫기

| 메서드 | 설명 |
|--------|------|
| `Open(string)` | Open Model |
| `Open(string, string)` | Open Model (with password) |
| `OpenUri(string)` | Open Uri |
| `OpenStream(StreamData)` | Open Stream |
| `OpenFileDialog()` | 모델 열기 다이얼로그 |
| `Close()` | Close Model |
| `IsOpen()` | 모델 열림 상태 확인 |
| `NewEmptyModel(string)` | 빈 모델 생성 |

### 모델 추가

| 메서드 | 설명 |
|--------|------|
| `Add(List<string>)` | Add Models |
| `Add(string[])` | Add Models |
| `AddStream(List<StreamData>)` | Add Stream |
| `BeginStream()` / `EndStream()` | 스트리밍 시작/종료 |
| `Append(List<string>)` | 모델 추가 (append 방식) |

### 모델 저장

| 메서드 | 설명 |
|--------|------|
| `SaveVIZ(string)` | 모델 VIZ 형식으로 저장 |
| `SaveVIZXML(string)` | 모델 VIZXML 형식으로 저장 |
| `SaveAsVIZ(string)` | 모델 VIZ 형식으로 저장 (다른이름) |
| `Save(SaveFileType, string, bool)` | 모델 저장 |
| `SaveFileDialog()` | 모델 저장 다이얼로그 |
| `SaveDuplicate(SaveFileType, string, bool)` | 중복 모델을 포함한 모델 저장 |

### 모델 내보내기

| 메서드 | 설명 |
|--------|------|
| `ExportVIZ(string)` | VIZ 파일 형식으로 내보내기 |
| `ExportVIZ(string, ModelExportFilter)` | 필터에 해당하는 개체를 VIZ로 내보내기 |
| `ExportVIZ(string, List<Node>)` | 지정된 개체를 VIZ로 내보내기 |
| `ExportVIZXML(string)` | VIZXML 파일 형식으로 내보내기 |
| `ExportVIZM(string)` | VIZM (Mobile) 파일 형식으로 내보내기 |
| `ExportVIZW(string)` | VIZW (Web) 파일 형식으로 내보내기 |
| `ExportObj(string)` | OBJ 파일 형식으로 내보내기 |
| `ExportSTL(string, ExportStlFileType)` | STL (ASCII/BINARY) 파일 형식으로 내보내기 |
| `ExportIdtf(string)` | IDTF 파일 형식으로 내보내기 |
| `ExportU3D(string)` | U3D 파일 형식으로 내보내기 |
| `ExportNode(int, string)` | 노드 내보내기 |
| `ExportNodes(string, List<Node>)` | 지정된 노드 내보내기 |
| `ExportParts(string, string)` | 지정된 모델의 모든 Part(부품) 파일로 내보내기 |

### 모델 변환

| 메서드 | 설명 |
|--------|------|
| `ConvertToVIZ(string, string, bool, FileVersion, bool)` | CAD 파일을 VIZ 파일 형식으로 변환 |
| `MergeToVIZ(List<string>, string, FileVersion, bool)` | 복수 개의 VIZ 파일을 단일 VIZ 파일로 저장(병합) |
| `ConvertToVIZW(string, string, bool, int, LogKind, bool)` | VIZWide3D 모델(*.VIZW) 변환 |
| `ExportSimplifiedModel(...)` | CAD/VIZ 파일의 단순화 간소화 모델 내보내기 |
| `MergeSingleNode(string, string)` | 단일 노드로 모델 병합 |

### 모델 정보

| 메서드 | 설명 |
|--------|------|
| `Contains(string, CompareOption)` | 모델 파일 중복 검사 |
| `GetModelInformation()` | 현재 로딩된 모델의 상세 정보 |
| `GetModelBoundBox(string)` | VIZ 파일의 BoundBox 반환 |
| `GetModelThumbnail(string)` | VIZ 파일 헤더에 포함된 Thumbnail 반환 |
| `GetModelStructure(string, bool)` | VIZ 파일의 Structure 반환 |
| `GetModelStructureDataSet()` | 모델 구조 정보를 DataSet 형식으로 반환 |
| `GetFileMetadata()` | Get File(VIZ) Metadata |

---

## Object3DManager (122 멤버)

### 하위 매니저 속성

| 속성 | 설명 |
|------|------|
| `Color` | 개체 색상 및 투명도 관리 |
| `Transform` | 개체 이동 및 회전 관리 |
| `GeometryProperty` | Geometry Property 관리 |
| `UDA` | UDA(User Define Attribute) / Property 관리 |
| `Find` | 검색 관리 |
| `LockedHidden` | 개체 잠금/숨김 관리 |
| `Group` | 개체 그룹 관리 |
| `Disassembly` | 개체 분해 관리 |
| `Material` | Material 관리 |
| `Primitivive` | Body Primitive 관리 |

### 이벤트

| 이벤트 | 설명 |
|--------|------|
| `OnObject3DSelected` | 개체 선택 이벤트 |
| `OnObject3DSelecting` | 개체 선택 전 이벤트 (화면의 선택 상태가 가시화 되기 전에 발생) |
| `OnObject3DRemoved` | 노드 삭제 이벤트 |
| `OnObject3DVisibleChangedEvent` | 개체 보이기/숨기기 상태 변경 이벤트 |

### 개체 표시/숨기기

| 메서드 | 설명 |
|--------|------|
| `Show(Object3DKind, bool)` | 개체 종류별 보이기/숨기기 |
| `Show(List<int>, bool)` | 인덱스 목록으로 보이기/숨기기 |
| `Show(List<Node>, bool)` | 노드 목록으로 보이기/숨기기 |
| `Show(GroupItem, bool)` | 그룹 항목 보이기/숨기기 |
| `Show(string, bool, bool)` | 키워드로 Show/Hide Objects |
| `ShowVIZXMLRoot()` | VIZXML 최상위 노드 보이기 |

### 개체 선택

| 메서드 | 설명 |
|--------|------|
| `Select(Object3dSelectionModes)` | 개체 선택 모드로 선택 |
| `Select(List<int>, bool, bool)` | 인덱스 목록으로 선택 |
| `Select(List<Node>, bool, bool)` | 노드 목록으로 선택 |
| `SelectByScreenPosition(int, int, bool)` | 화면상의 X, Y 좌표로 개체 선택 |
| `GetObjectByScreenPosition(int, int)` | 해 화면 X, Y 좌표로 개체 가져오기 |
| `SelectByBox(Object3DSelectionBoxModes)` | 선택 상자로 선택 |
| `HasSelectedObjects()` | 선택된 개체 유무 반환 |
| `GetSelectedObjectVisibleStatus()` | 선택된 개체의 보이기/숨기기 상태 반환 |
| `HitTest(int, int)` | 화면 X, Y 좌표로 개체 히트 테스트 |

### 개체 조회

| 메서드 | 설명 |
|--------|------|
| `FromFilter(Object3dFilter)` | 필터로 개체 가져오기 |
| `FromDepth(int, bool)` | Depth로 개체 가져오기 |
| `FromIndex(int)` | 인덱스로 개체 가져오기 |
| `FromZone(BoundBox3D, BoundBoxSearchOption, bool)` | 영역 내의 개체 반환 |
| `FromScreen(bool, LeafNodeKind)` | 화면에 해당하는 개체 반환 |
| `GetNodes(string)` | 해당 이름의 노드 반환 |
| `GetNodes(List<string>, bool)` | 노드 이름으로 노드 인덱스 반환 |
| `GetNodes(List<int>, bool)` | 인덱스 목록으로 노드 가져오기 |
| `GetNodePath(int)` | 노드 경로 반환 |
| `GetNodeKind(int)` | 인덱스에 해당하는 노드의 유형(Assembly, Part, Body) 반환 |
| `GetNodeCount()` | 노드(Assembly + Part + Body) 개수 반환 |
| `GetChildObject3d(int, Object3DChildOption, bool)` | 하위 개체 가져오기 |
| `GetParentIndex(int)` | 상위 노드 인덱스 반환 |
| `GetNodeIdByNodePath(string)` | 노드 패스(경로)로 노드 아이디(ID) 검색 반환 |

### 개체 조작

| 메서드 | 설명 |
|--------|------|
| `Delete(List<int>)` | 지정된 인덱스의 개체 삭제 |
| `Delete(List<Node>)` | 지정된 노드의 개체 삭제 |
| `DeleteSelectedObject3D(bool)` | 선택된 개체 삭제 |
| `Rename(int, string)` | 개체 이름 변경 |
| `ReplaceName(string, string)` | Replace Node Name |
| `CopyNodes(bool)` | 선택된 노드 복사 |
| `CopyNodes(List<Node>, bool)` | 지정된 노드 복사 |
| `MergeAssembly(List<int>, bool)` | 지정된 어셈블리 단위를 단일 노드로 병합 |
| `SplitObjects(List<Node>, int, bool)` | 모델 자르기 |
| `RemoveNodeWithoutBody(bool)` | 형상(Body) 노드가 없는 노드 제거 |
| `RemoveBodyWithoutShape()` | 형상(Shape)이 없는 Body 노드 제거 |
| `RemoveObjectsWithDuplicateNames()` | 중복 이름의 개체 제거 |

### 공간/바운딩 정보

| 메서드 | 설명 |
|--------|------|
| `GetBoundBox(List<Node>, bool)` | 지정된 노드의 BoundBox 반환 |
| `GetBoundBox(List<int>, bool)` | 지정된 인덱스의 BoundBox 반환 |
| `GetCenter(List<Node>, bool)` | 지정된 노드의 중심점 반환 |
| `GetCenter(List<int>, bool)` | 지정된 인덱스의 중심점 반환 |
| `GetEdgeVertex(int, bool)` | 개체의 Edge Vertex 정보 반환 |
| `GetOsnapPoint(int)` | Osnap Point 정보 반환 |

---

## ReviewManager (Note + Measure + UserView 통합)

### 하위 매니저

| 속성 | 설명 |
|------|------|
| `Note` | 노트 관리 |
| `Measure` | 측정 관리 |
| `UserView` | 사용자 뷰 관리 |
| `DrawingMarkup` | 그리기 마크업 |
| `Comment` | 리뷰 주석 |
| `Symbol` | Symbol |
| `Items` | 리뷰 (노트 및 측정) 아이템 목록 |

### ReviewKind (리뷰 항목 종류)

| 값 | 설명 |
|----|------|
| `RK_SURFACE_NOTE` | Surface Note (표면노트) |
| `RK_2D_NOTE` | 2D Note |
| `RK_3D_NOTE` | 3D Note |
| `RK_USER_VIEW` | User View (사용자 뷰) |
| `RK_DRAW` | Draw |
| `RK_MEASURE_POS` | 좌표 |
| `RK_MEASURE_DISTANCE` | 거리 |
| `RK_MEASURE_ANGLE` | 각도 |
| `RK_MEASURE_EDGE_LENGTH` | Edge Length |
| `RK_MEASURE_CIRCLE_CENTER` | Circle Center |
| `RK_MEASURE_CIRCLE_RADIUS` | Circle Radius |
| `RK_MEASURE_POINT_DISTANCE` | 거리(점대점 측정) |
| `RK_MEASURE_PART_MIN_DISTANCE` | Part Min Distance |
| `RK_MEASURE_LINKED_DISTANCE` | 연속거리 측정 |
| `RK_MEASURE_BOUNDBOX` | Bound Box |
| `RK_MEASURE_SURFACE_ANGLE` | Surface Angle |
| `RK_MEASURE_PROJECTED_AREA` | 투영 면적 |
| `RK_FOLDER` | 폴더 |

### 리뷰 파일 관리

| 메서드 | 설명 |
|--------|------|
| `Open(string)` | 리뷰 파일 열기 |
| `OpenFileDialog(bool)` | 리뷰 파일 열기 다이얼로그 |
| `Import(string, bool)` | 리뷰 정보 추가(가져오기) |
| `Save(string, string)` | 리뷰 파일 저장 |
| `SaveAs(string, string)` | 리뷰 파일 다른이름으로 저장 |
| `SaveAsJson(string)` | Json 파일 저장 |
| `Export(string, List<int>)` | 리뷰 항목 내보내기 |
| `IsReviewFile(string)` | 리뷰 파일 여부 반환 |
| `IsReviewDataChanged()` | 리뷰 정보 변경 여부 반환 |

### 리뷰 항목 조작

| 메서드 | 설명 |
|--------|------|
| `GetCount()` | 리뷰 항목 개수 반환 |
| `GetID(int)` | 리뷰 아이디의 인덱스(INDEX)를 아이디(ID)로 반환 |
| `GetItem(int)` | 리뷰 아이템 반환 |
| `UpdateText(int, string)` | 텍스트 수정 |
| `Select(int, bool, bool, bool)` | 리뷰 항목 선택/해제 |
| `Select(bool)` | 리뷰 항목 전체 선택(해제) |
| `Show(int, bool)` | 리뷰 보이기/숨기기 |
| `Show(ReviewKind, int, bool)` | 특정 유형, 특정 Flag 항목 조회 |
| `Show(bool)` | 리뷰 전체 보이기/숨기기 |
| `Delete(int)` | 리뷰 삭제 |
| `Clear()` | Clear Review |
| `AllowSelection(int, bool)` | 해당 리뷰 선택 활성화/비활성화 |
| `AllowMove(int, bool)` | 해당 리뷰 이동 활성화/비활성화 |
| `FixedText(int, bool)` | 해당 리뷰 텍스트 고정 활성화/비활성화 |
| `EnableDepthTest(int, bool)` | 깊이버퍼 사용 설정 (True시 리뷰가 모델 회전에 따라 모델 뒤로 숨음) |

---

## NoteManager

### 주요 메서드

| 메서드 | 설명 |
|--------|------|
| `AddSurfaceNote()` | Surface Note 추가 (마우스 입력 모드) |
| `Add2DNote(string)` | 2D Note 추가 |
| `Add3DNote(string, Vertex3D)` | 3D Note 추가 |
| `UpdateText(int, string)` | 노트 텍스트 수정 |
| `SetStyle(NoteStyle)` | 노트 스타일 설정 |
| `ShowStyleDialog()` | 노트 스타일 다이얼로그 표시 |

---

## MeasureManager

### 주요 메서드

| 메서드 | 설명 |
|--------|------|
| `AddPosition()` | 좌표 측정 (마우스 입력) |
| `AddDistance()` | 거리 측정 (마우스 입력) |
| `AddAngle()` | 각도 측정 (마우스 입력) |
| `AddPointDistance()` | 점대점 거리 측정 |
| `AddEdgeLength()` | Edge 길이 측정 |
| `AddCircleCenter()` | 원 중심 측정 |
| `AddCircleRadius()` | 원 반지름 측정 |
| `AddPartMinDistance()` | Part간 최소 거리 측정 |
| `AddLinkedDistance()` | 연속 거리 측정 |
| `AddBoundBox()` | Bound Box 측정 |

---

## SectionManager

### 주요 메서드

| 메서드 | 설명 |
|--------|------|
| `Add(SectionAxis, float)` | 단면 추가 (축, 위치) |
| `Add(Vertex3D, Vector3D)` | 단면 추가 (점, 법선) |
| `Delete(int)` | 단면 삭제 |
| `Clear()` | 전체 단면 삭제 |
| `GetItems()` | 단면 목록 반환 |
| `Show(int, bool)` | 단면 보이기/숨기기 |

---

## ViewManager (주요 속성/메서드)

### 하위 매니저

| 속성 | 설명 |
|------|------|
| `XRay` | X-Ray 뷰 관리 |
| `MouseBasedObjectMove` | 마우스 기반 객체 이동 |
| `MiniView` | MiniView 관리 |
| `ModelComparison` | 모델 비교 관리 |
| `GroupSilhouetteEdge` | 그룹 실루엣 엣지 |
| `KeyboardBasedTransform` | 키보드 기반 변환 |
| `Watermark` | 워터마크 관리 |
| `VertexColor` | 정점 색상 |
| `ScreenAxisRotation` | 화면 축 회전 |
| `ReferenceAxis` | 참조 축 |
| `Toolbar` | 툴바 |
| `Message` | 메시지 |

### Drawing2DViewManager (2D 뷰 관련)

| 메서드 | 설명 |
|--------|------|
| `AddCanvasBy2DView(int, int)` | 2D View 캔버스 추가 생성 |
| `RemoveCanvasBy2DView(int, bool)` | 2D View 캔버스 제거 |
| `SetCanvasSize(int, int)` | 2D View 화면 크기 변경 |
| `GetCanvasCountBy2DView()` | 2D View 캔버스 수 반환 |
| `UndoFrom2DView()` | 2D View Undo |
| `RedoFrom2DView()` | 2D View Redo |

---

## 참고

- 전체 9,390 멤버 중 핵심 API 위주로 추출
- 한글 설명이 깨지는 부분은 원본 XML의 인코딩 문제 (내용은 정확)
- 리플렉션 기반 시그니처 → `VIZCore3D.NET-API.md` 참조
- XML 원본 파일: `D:\API\VIZCore3D.NET.xml`
