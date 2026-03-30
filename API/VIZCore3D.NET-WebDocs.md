# VIZCore3D.NET 온라인 API 문서
> 소스: https://softhills.net/SHDC/VIZCore3D.NET/Help/html/72096ccb-07bf-4d48-a351-53f5b3d4ac10.htm
> 어셈블리: VIZCore3D.NET.dll v2.8.25.1215
> 크롤링 일자: 2026-02-17
> 총 25개 핵심 클래스 페이지 수집

---

## 네임스페이스 개요

| 네임스페이스 | 클래스 | 열거형 | 비고 |
|---|---|---|---|
| VIZCore3D.NET | 3 | 2 | VIZCore3DControl (메인 컨트롤) |
| VIZCore3D.NET.Data | ~80 | ~90 | Node, BoundBox3D, Vector3D 등 데이터 클래스 |
| VIZCore3D.NET.Manager | ~90 | ~40 | 핵심 Manager 클래스 (ModelManager, ViewManager 등) |
| VIZCore3D.NET.Dialogs | ~81 | 0 | UI 대화상자 (AboutDialog, ExportDialog 등) |
| VIZCore3D.NET.Utility | 14 | 3 | IniFile, ColorHelper 등 유틸리티 |
| VIZCore3D.NET.Extension.Generic | 10 | 1 | GenericDataManager 등 |
| VIZCore3D.NET.Extension.RobotInterface | 5 | 1 | ATXManager 등 |
| VIZCore3D.NET.Importer | 12 | 5 | RevFileAnalyzer, ShxAttribute 등 |

---

# 1. VIZCore3DControl (메인 컨트롤)

**네임스페이스:** VIZCore3D.NET
**설명:** VIZCore3D.NET Main Control
**상속:** Object → MarshalByRefObject → Component → Control → ScrollableControl → ContainerControl → UserControl → **VIZCore3DControl**

### 주요 Manager 속성 (~40개)
Animation, Area, Clash, Model, View, Section, Drawing2D, TextDrawing 등

### 주요 메서드
| 메서드 | 설명 |
|---|---|
| BeginUpdate() / EndUpdate() | 렌더링 제어 (일괄 업데이트) |
| ShowProgressForm() | 진행 상황 표시 |
| ShowWaitForm() | 대기 폼 표시 |
| ShowSettingDialog() | 설정 다이얼로그 |
| ShowTooltip() / HideTooltip() | 툴팁 제어 |

### 이벤트
| 이벤트 | 설명 |
|---|---|
| OnInitializedVIZCore3D | VIZCore3D 초기화 완료 |
| OnToolbarItemClicked | 툴바 항목 클릭 |
| OnVIZCore3DKeyDown / KeyUp | 키보드 이벤트 |

---

# 2. ModelManager (모델 관리)

**상속:** Object → VIZCoreBase → ModelManager
**설명:** VIZCore3D.NET Model Manager

### Properties (30개)

| 속성 | 설명 |
|---|---|
| AddFilter | 추가 필터 |
| AllowDuplicateModel | 모델 중복 허용 여부 |
| BoundBox | 모델 전체 경계 상자 |
| Count | 모델 파일 개수 |
| EnableBody | Body 노드 사용 여부 |
| EnableUndoRedo | Undo/Redo 활성화 |
| Files | 모델 파일 목록 |
| GenerateEdgeData | Edge 데이터 생성 여부 |
| MeshCount | Mesh 개수 |
| OpenFilter / SaveFilter / ExportFilter | 파일 필터 |
| Security | 모델 보안 관리 |

### Methods (주요)

**모델 열기/추가:**
Open, Add, Append, OpenStream, AddStream, OpenFileDialog, AddFileDialog

**모델 저장:**
SaveVIZ, SaveAsVIZ, SaveVIZXML, SaveAsVIZXML, SaveFileDialog

**모델 변환:**
ConvertToVIZ, ConvertToVIZW, MergeToVIZ

**내보내기:**
ExportVIZ, ExportObj, ExportSTL, ExportU3D, ExportIdtf, ExportVIZW, ExportVIZM, ExportNodes, ExportParts, ExportGrid, ExportSimplifiedModel, ExportAttribute, ExportModelStructureDatabase

**모델 정보:**
GetModelInformation, GetModelStructure, GetModelBoundBox, GetModelThumbnail, GetFileMetadata, GetModelStructureDataSet

**기타:**
Close, IsOpen, Contains, NewEmptyModel, RebuildBoundingBox, RemoveNodes

### Events
| 이벤트 | 설명 |
|---|---|
| OnModelOpenedEvent | 모델 열기 |
| OnModelClosedEvent | 모델 닫기 |
| OnModelProgressChangedEvent | 로드 진행률 |
| OnStreamProgressChangedEvent | 스트림 진행률 |

---

# 3. Object3DManager (3D 개체 관리)

**상속:** Object → VIZCoreBase → Object3DManager

### Properties (11개)
| 속성 | 설명 |
|---|---|
| AllowDeleteObjects | 개체 삭제 가능 여부 (기본 True) |
| Color | 개체 색상/투명도 관리 |
| Disassembly | 개체 분해 관리 |
| Find | 검색 관리 |
| GeometryProperty | Geometry Property 관리 |
| Group | 개체 그룹 관리 |
| LockedHidden | 개체 잠금숨김 관리 |
| Material | Material 관리 |
| Primitivive | Body Primitive 관리 |
| Transform | 개체 이동/회전 관리 |
| UDA | UDA (User Define Attribute) 관리 |

### Methods (~80개, 주요)

**개체 조회:**
- `FromIndex(Int32)` — 인덱스로 개체 조회
- `FromDepth(Int32, Boolean)` — Depth로 조회
- `FromFilter(Object3dFilter)` — 필터로 조회
- `FromScreen(Boolean, LeafNodeKind)` — 뷰 화면 개체
- `FromZone(BoundBox3D, BoundBoxSearchOption, Boolean)` — 영역 내 개체

**노드 정보:**
- `GetNodes(String)` — 이름으로 노드 반환
- `GetNodePath(Int32)` — 노드 경로
- `GetNodeKind(Int32)` — 노드 유형 (Assembly/Part/Body)
- `GetNodeNameMap()` — 전체 노드 이름-인덱스 맵
- `GetBoundBox(List<Node>, Boolean)` — 바운드박스
- `GetCenter(List<Node>, Boolean)` — 중심점
- `GetChildObject3d(Int32, Object3DChildOption, Boolean)` — 하위 노드

**선택:**
- `Select(List<Node>, Boolean, Boolean)` — 개체 선택
- `SelectByBox()` — 상자 선택
- `SelectByScreenPosition(Int32, Int32)` — 화면 좌표 선택
- `GetSelectedNodes()` — 선택된 노드 반환
- `HasSelectedObjects()` — 선택 여부

**가시성:**
- `Show(List<Node>, Boolean)` — 보이기/숨기기
- `Show(String, Boolean, Boolean)` — 키워드 기반

**기타:**
- `Delete(List<Node>)` — 삭제
- `Rename(Int32, String)` — 이름 변경
- `CopyNodes(List<Node>, Boolean)` — 노드 복사
- `MergeAssembly(List<Node>, Boolean)` — 단일 노드 병합
- `SplitObject(Int32, Boolean, Int32)` — 모델 자르기

### Events (4개)
| 이벤트 | 설명 |
|---|---|
| OnObject3DSelected | 개체 선택 |
| OnObject3DSelecting | 선택 이전 (가시화 전 발생) |
| OnObject3DRemoved | 노드 삭제 |
| OnObject3DVisibleChangedEvent | 보이기/숨기기 변경 |

---

# 4. ViewManager (뷰 관리)

**상속:** Object → VIZCoreBase → ViewManager

### Properties (65개, 주요)

| 속성 | 설명 |
|---|---|
| BackgroundColor1 / BackgroundColor2 | 배경색 |
| BackgroundMode | 배경 모드 |
| EnableAnimation | 애니메이션 활성화 |
| EnableAutoFit | 화면 자동 맞춤 |
| EnableSelection | 개체 선택 활성화 |
| EnableHardwareAcceleration | 하드웨어 가속 |
| FOV | 투시 시야각 (45~74도) |
| Navigation | Pan, Rotate, Orbit, Walk, Fly |
| Projection | 투영 방식 (Orthographic/Perspective) |
| SelectionColor | 선택 색상 |
| SelectionMode | 선택 유형 (음영, 외곽선 등) |
| Size | 3D 뷰 영역 크기 |
| XRay | X-Ray 모드 관리 |
| FilterAreaBlur | 영역 흐림 효과 |
| SilhouetteEdge | 실루엣 엣지 효과 |
| EnvironmentLight | 환경 조명 |
| MiniView | 미니뷰 관리 |
| Toolbar | 툴바 관리 |
| Watermark | 워터마크 관리 |

### Methods (~90개, 주요)

**카메라 제어:**
- `MoveCamera(CameraDirection)` — 방향 이동
- `MoveCamera(Vertex3D)` — 위치 중심 이동
- `RotateCamera(AxisDirection, Single)` — 회전
- `FitToView()` — 화면 맞춤
- `FlyToObject3d(List<Node>, Single)` — 개체로 비행
- `GetCameraData() / SetCameraData(CameraData)` — 카메라 데이터
- `SetPivotPosition(Vertex3D)` — 회전 피벗
- `SetPerspectiveCamera(Vector3D, Vector3D)` — 투시 카메라
- `BoxZoom()` — 박스 줌
- `ZoomIn() / ZoomOut()` — 확대/축소

**화면 캡처:**
- `CaptureImage()` — 이미지 캡처
- `CaptureImageToClipboard()` — 클립보드 복사

**좌표 변환:**
- `ScreenToWorld(Vertex3D, Boolean)` — 2D→3D
- `WorldToScreen(Vertex3D, Boolean)` — 3D→2D

**기타:**
- `GetRenderMode() / SetRenderMode()` — 렌더링 모드
- `Ghost()` — 임시 투명화
- `ResetView()` — 초기 뷰
- `BeginBackgroundRenderingMode() / EndBackgroundRenderingMode()` — 백그라운드 렌더링

### Events (17개)
| 이벤트 | 설명 |
|---|---|
| OnCameraStateChangedEvent | 카메라 상태 변경 |
| OnViewContextMenuOpeningEvent | 컨텍스트 메뉴 |
| OnViewDefaultMouse*Event | 마우스 이벤트 (Down/Up/Move/DoubleClick/Wheel) |
| OnViewDragDrop / DragEnter / DragLeave / DragOver | 드래그 이벤트 |
| OnAreaSelectionBeginEvent / EndEvent | 영역 선택 |
| OnViewToolbarViewChanged/ChangingEvent | 툴바 뷰 변경 |

---

# 5. ColorManager (색상 관리)

**상속:** Object → VIZCoreBase → ColorManager

### Methods (~55개, 주요)

| 메서드 | 설명 |
|---|---|
| SetColor(Color) | 선택 개체 색상 설정 |
| SetColor(List\<Node\>, Color) | 지정 노드 색상 설정 |
| GetColor() | 선택 개체 색상 반환 |
| SetAlpha(Int32) | 투명도 설정 (0~255) |
| SetTransparency(Int32) | 투명도 설정 |
| SetColorAndAlpha(List\<Node\>, Color, Int32) | 색상+투명도 동시 설정 |
| RestoreColor() | 선택 개체 색상 초기화 |
| RestoreColorAll() | 전체 색상 초기화 |
| RestoreAlpha() | 투명도 초기화 |
| RestoreAll() | 전체 색상+투명도 초기화 |
| SetDefaultColor(List\<Node\>, Color) | 기본 색상 설정 |
| ApplyDefaultColor() | 기본 색상 적용 |
| ChangeColorDialog() | 색상 변경 다이얼로그 |
| ChangeAlphaDialog() | 투명도 변경 다이얼로그 |

### Events
| 이벤트 | 설명 |
|---|---|
| OnColorChangedEvent | 색상 변경 후 |

---

# 6. FindManager (검색 관리)

**상속:** Object → VIZCoreBase → FindManager

### Methods (9개)
| 메서드 | 설명 |
|---|---|
| QuickSearch(String, Boolean) | 이름으로 노드 검색 |
| QuickSearch(List\<String\>, Boolean, Boolean, Boolean, Boolean, Boolean, Boolean) | 빠른 검색 |
| ShowQuickSearchDialog() | 검색 다이얼로그 |
| GetFunctionGroup() | 유형별 모델 그룹핑 |
| GetOutsideLeafAssembly() | 외형 검색 (Leaf Assembly) |
| GetOutsidePart() | 외형 검색 (Part) |
| ClearSearchNodeNote() | 검색 결과 노트 삭제 |

---

# 7. SelectionBoxManager (선택상자 관리)

**상속:** Object → VIZCoreBase → SelectionBoxManager

### Properties
| 속성 | 설명 |
|---|---|
| Items | 선택상자 목록 |
| MouseSelectionMode | 마우스 선택 모드 (기본 False) |

### Methods (~50개, 주요)
| 메서드 | 설명 |
|---|---|
| Add(BoundBox3D, Color, Color, String) | 선택상자 추가 |
| Clear() | 전체 삭제 |
| Delete() | 삭제 |
| Divide() | 분할 |
| Merge() | 병합 |
| Select(Int32) | 선택 |
| Show(Boolean) | 보이기/숨기기 |
| Focus() | 포커스 |
| GetObject3D() | 포함 개체 반환 |
| ExportVIZ(Int32, String, Boolean) | VIZ 내보내기 |
| Grouping(List\<Int32\>) | 그룹화 |
| SetSize(Int32, BoundBox3D) | 크기 변경 |
| SetLabel() | 레이블 설정 |

### Events (10개)
OnSelectionBoxSelectedEvent, OnSelectionBoxDeselectedEvent, OnSelectionBoxDeletedEvent, OnSelectionBoxClearedEvent, OnSelectionBoxDividedEvent, OnSelectionBoxMergedEvent, OnSelectionBoxDragEvent, OnSelectionboxResizedEvent, OnSelectionBoxGroupItemResizedEvent, OnSelectionBoxAddSelectionEvent

---

# 8. NoteManager (노트 관리)

**상속:** Object → VIZCoreBase → NoteManager

### Properties (27개, 주요)
| 속성 | 설명 |
|---|---|
| Items | 노트 아이템 목록 |
| FontSize / FontColor / FontBold | 글자 설정 |
| ArrowColor / ArrowWidth | 화살표 설정 |
| LineColor / LineWidth | 지시선 설정 |
| BackgroundColor | 배경 색상 |
| BackgroudTransparent | 배경 투명 |
| UseSymbol / SymbolSize / SymbolFontSize | 심벌 설정 |
| Visible | 전체 보이기/숨기기 |

### Methods (112개, 주요 패턴)

**2D 노트:** AddNote2D (19개 오버로드), AddNote2DDialog
**3D 노트:** AddNote3D (17개 오버로드), AddNote3DDialog
**표면 노트:** AddNoteSurface (20개 오버로드), AddNoteSurfaceDialog, AddNoteSurfacePickModel
**TextObject:** AddSurfaceTextObjectNote, Add3DNoteSurfaceDialog

**관리:**
- Delete() / Delete(Int32) / Delete(List\<Int32\>) — 삭제
- Clear() — 초기화
- Show(Boolean) / Show(Int32, Boolean) — 보이기/숨기기
- EditNoteText() / EditNoteTextDialog() — 텍스트 수정
- GetStyle() / SetStyle(NoteStyle) — 스타일
- ExportJson() — JSON 내보내기
- FindOverlappingItems(Boolean) — 겹침 검색

---

# 9. MeasureManager (측정 관리)

**상속:** Object → VIZCoreBase → MeasureManager

### Properties
| 속성 | 설명 |
|---|---|
| Items | 측정 아이템 |
| RepeatMode | 연속 측정 모드 (기본 True) |
| Visible | 전체 보이기/숨기기 |

### Methods (98개, 주요 카테고리)

**일반 측정:** AddBasicDistance, AddBasicPosition, AddBasicAngle
**거리:** AddDistance, AddDistanceAxialDirection(X/Y/Z), AddDistanceContinuous, AddDistanceMinimum, AddDistanceParallelPlane, AddDistanceBOP, AddDistanceCOP
**각도:** AddAngle, AddCustom3PointAngle
**면적:** AddArea, AddProjectedArea
**바운드박스:** AddBoundBox, AddBoundBoxByPlane
**구/실린더:** AddSphereCenter, AddSphereRadius, AddCylinderCircleRadius, Add3PointCircleRadius
**교차점:** AddCylinderCylinderAxisCrossPoint, AddIntersectionOfLineAndPlane
**사용자 정의:** AddCustomDistance, AddCustomAxisDistance, AddCustomLinkedDistance 등

**관리:**
- Delete() / Clear() — 삭제
- Show(Boolean) — 보이기/숨기기
- GetStyle() / SetStyle(MeasureStyle) — 스타일
- ExportJson() — JSON 내보내기
- CancelStep() — 측정 단계 취소

### Events
| 이벤트 | 설명 |
|---|---|
| OnAddMeasureEvent | 측정 호출 |
| OnMeasureIntersectionPointEvent | 교차점 측정 결과 |

---

# 10. SectionManager (단면 관리)

**상속:** Object → VIZCoreBase → SectionManager

### Properties (15개)
| 속성 | 설명 |
|---|---|
| Sections | Section 목록 |
| SelectedItem | 현재 선택된 Section |
| Clipping | Clipping Mode |
| ShowSectionPlane / ShowSectionLine / ShowSectionFill | 단면 표시 설정 |
| SectionLineColor / SectionFillPlaneColor | 색상 |
| EnableSectionPlaneRotation(XY/YZ/ZX) | 평면 회전 활성화 |

### Methods (62개, 주요)
| 메서드 | 설명 |
|---|---|
| Add(Boolean, Axis) | 단면 추가 |
| AddBox() | 단면상자 추가 |
| Delete() / Clear() | 삭제 |
| Select(Int32) | 선택 |
| Show(Section, Boolean) | 보이기/숨기기 |
| InvertDirection() | 방향 전환 |
| SetBoxSize(Int32, BoundBox3D) | 상자 크기 변경 |
| GetCenter() / SetCenter() | 중심점 |
| GetDirection() / GetNormal() | 방향/노말 |
| GetSectionNode(Int32, Int32) | 단면 적용 모델 |
| ExportVIZ(Section, String, Boolean) | VIZ 내보내기 |
| ShowSectionDialog() | 단면 다이얼로그 |

### Events (4개)
OnSectionBeforeAddEvent, OnSectionAfterAddEvent, OnSectionEvent, OnSectionHandleEvent

---

# 11. ReviewManager (리뷰 관리)

**상속:** Object → VIZCoreBase → ReviewManager

### Properties (10개)
| 속성 | 설명 |
|---|---|
| Items | 리뷰 (노트+측정) 아이템 목록 |
| Note | 노트 기능 |
| Measure | 측정 기능 |
| Comment | 리뷰 주석 |
| DrawingMarkup | 그리기 마크업 |
| Symbol | 심벌 |
| UserView | 사용자 뷰 |
| EnableSelection | 리뷰 항목 선택 활성화 |
| EnableArrowSelection | 지시선 선택 활성화 |

### Methods (54개, 주요)
| 메서드 | 설명 |
|---|---|
| Open() / Save() / SaveAs() | 리뷰 파일 열기/저장 |
| Import() / Export() | 가져오기/내보내기 |
| SaveAsJson() | JSON 저장 |
| AddFolder() | 폴더 추가 |
| Delete() / Clear() | 삭제 |
| Select(Boolean) | 선택/해제 |
| Show(Boolean) | 보이기/숨기기 |
| AllowMove(Int32, Boolean) | 이동 허용 |
| AllowSelection(Int32, Boolean) | 선택 허용 |
| FixedText(Int32, Boolean) | 텍스트 고정 |

### Events (7개)
OnReviewChangedEvent, OnReviewDeleteEvent, OnReviewDeletingEvent, OnReviewDeletedEvent, OnReviewHideEvent, OnReviewMeasureStyleEvent, OnReviewNoteStyleEvent

---

# 12. TransformManager (변환 관리)

**상속:** Object → VIZCoreBase → TransformManager

### Properties (6개)
| 속성 | 설명 |
|---|---|
| EnableHandle | 핸들 활성화 |
| HandleMode | 핸들 모드 |
| HandleMoveOffset | Shift 키 이동값 |
| HandleRotationOffset | Shift 키 회전각 |
| TransformAngle | 회전 각도 (기본 90) |
| TranslationInterval | 이동 간격 (기본 100mm) |

### Methods (59개, 주요)
- **Move** (9 오버로드): 선택/지정 개체 이동
- **MoveTo** (7 오버로드): 지정 위치로 이동
- **MoveToTarget** (3 오버로드): 대상 방식 이동
- **Rotate** (8 오버로드): 회전
- **RotateAround**: 기준점 축 회전
- **Scale** (4 오버로드): 크기 설정
- **Transform** (2 오버로드): 매트릭스 기반 이동/회전
- **RestoreTransform** (5): 이동/회전 초기화
- **GetTransform** (3): 변환 매트릭스 조회
- **MoveDialog() / RotateDialog()**: 대화상자

### Events (3개)
OnHandleDragFinishedEvent, OnObjectMovedEvent, OnObjectRotatedEvent

---

# 13. StructureManager (구조 관리)

**상속:** Object → VIZCoreBase → StructureManager

### Methods (37개, 주요)
| 메서드 | 설명 |
|---|---|
| CreateNode(Int32, String, String) | 노드 생성 |
| CreateNodes(List\<NewNodeItem\>) | 복수 노드 생성 |
| CreateBody(Int32, String) | Body 노드 생성 |
| CopyNodes() | 노드 복사 |
| DuplicateNode() | 노드 복제 |
| MoveNodes(List\<Node\>, Int32) | 노드 이동 (12 오버로드) |
| LinkExternalFile(Int32, String) | VIZ 파일 연결 |
| LinkExternalNode(Int32, String, String) | VIZ 노드 연결 |
| Rename(Int32, String) | 이름 변경 |
| GetMaxId() | 사용 가능 MAX Node ID |
| RebuildData() | 데이터 재구성 |

---

# 14. ClashManager (간섭검사 관리)

**상속:** Object → VIZCoreBase → ClashManager

### Properties
| 속성 | 설명 |
|---|---|
| ClashTestCount | 테스트 개수 |
| EnableMultiThread | 멀티스레드 검사 |
| IsBusy | 비동기 작업 중 |
| Items | 간섭검사 목록 |

### Methods (24개, 주요)
| 메서드 | 설명 |
|---|---|
| Add() | 간섭검사 추가 |
| PerformInterferenceCheck() | 수행 (4 오버로드) |
| GetClashTest() / GetItem() | 목록 조회 |
| GetResultItem() | 결과 조회 |
| Delete() / Clear() | 삭제 |
| Update() | 조건 변경 |
| ExportClashTestTask() / ImportClashTestTask() | 저장/열기 |
| ShowResultSymbol() | 결과 심벌 표시 |

### Events
| 이벤트 | 설명 |
|---|---|
| OnClashProgressEvent | 진척률 |
| OnClashTestFinishedEvent | 완료 |

---

# 15. AnimationManager (애니메이션 관리)

**상속:** Object → VIZCoreBase → AnimationManager

### Properties
| 속성 | 설명 |
|---|---|
| Current | 현재 선택된 Animation |
| CurrentPlayingTime | 재생 시간 |
| PlayingTime | 전체 재생 시간 |
| KeyItems | Animation Key 목록 |
| UseEffect | 기본 효과 사용 여부 |

### Methods (33개, 주요)
Add, Delete, Clear, AddKey, DeleteKey, CopyKey, Play, Pause, Start, Select, ExportAVI, ImportAVI, MoveKey, ScreenToFile

### Events
OnAnimationPlaybackFinishedEvent, OnAnimationPlaybackPositionChangedEvent

---

# 16. WalkthroughManager (워크스루 관리)

**상속:** Object → VIZCoreBase → WalkthroughManager

### Properties (26개, 주요)
| 속성 | 설명 |
|---|---|
| Avatar | 아바타 |
| AvatarHeight | 아바타 키 (mm) |
| AvatarCollisionRadius | 충돌 반경 (mm) |
| AvatarPosition / AvatarCameraPosition | 위치 |
| Speed | 선속도 (m/s) |
| AngularSpeed | 가속도 (deg/s) |
| UseAvatarCollision / UseAvatarGravity | 충돌/중력 |
| LockZAxis | Z축 고정 |
| AvatarEquip / AvatarPath | 하위 매니저 |

### Methods (16개)
Move, Rotate, Up, ViewRotate, ZoomIn, ZoomOut, SetPosition, SetDirection, DetectAvatarCollision, ClearAvatarCollision, SetAvatarPose, ResetAvatarTexture

---

# 17. SettingManager (설정 관리)

**상속:** Object → VIZCoreBase → SettingManager

### Methods (6개)
| 메서드 | 설명 |
|---|---|
| Export() / Export(String) | 설정 내보내기 |
| ExportDialog() | 내보내기 대화상자 |
| Load() / Load(String) | 설정 불러오기 |
| LoadDialog() | 불러오기 대화상자 |

---

# 18. ShapeDrawingManager (도형 그리기)

**상속:** Object → VIZCoreBase → ShapeDrawingManager

### Properties
| 속성 | 설명 |
|---|---|
| DepthTest | 깊이버퍼 사용 |
| VertexColor | VertexColor 관리 |

### Methods (41개, 주요)
| 메서드 | 설명 |
|---|---|
| AddLine() | 실선 추가 |
| AddDashLine() | 점선 추가 |
| AddArrow() | 화살표 추가 (4 오버로드) |
| AddBox() | Box 추가 |
| AddCylinder() | 실린더 추가 |
| AddSphere() | 구 추가 |
| AddCircle() | 원 추가 |
| AddCube() | 정육면체 추가 |
| AddPlane() | 평면 추가 |
| AddVertex() | Vertex 추가 |
| DrawCapsule() | 캡슐 그리기 |
| DrawCircle() / DrawRectangle() | 원/사각형 그리기 |
| Delete(Int32) / Clear() | 삭제 |
| Show(Boolean) | 보이기/숨기기 |
| SetMaterial() | Material 설정 |

---

# 19. DrawingMarkupManager (그리기 마크업)

**상속:** Object → VIZCoreBase → DrawingMarkupManager

### Properties (7개)
Enable, LineColor (기본 흰색), LineStyle (기본 SOLID), LineWidth (기본 3), TextColor (기본 빨간색), TextShadow (기본 true), TextSize (기본 24)

### Methods (8개)
Add, Delete, EnterDrawMode, ExitDrawMode (3 오버로드), ShowAllItem, StopDrawing

---

# 20. Node (데이터 클래스)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → VIZCoreBase → Node

### Properties (18개)
| 속성 | 설명 |
|---|---|
| ID | 고유 식별자 |
| Index | 인덱스 |
| NodeName | 이름 |
| NodePath | 경로 |
| Kind | 노드 유형 |
| Depth | 깊이 |
| ParentIndex | 상위 노드 인덱스 |
| ChildCount | 하위 노드 수 |
| Selected | 선택 상태 |
| Visible | 가시성 |
| FileNode | 파일 노드 |
| UnloadedNode | 언로드 노드 |

### Methods (35개, 주요)
| 메서드 | 설명 |
|---|---|
| GetBoundBox() | 바운드박스 |
| GetCenter() | 중심점 |
| GetColor() / SetColor() / ResetColor() | 색상 |
| SetTransparency() / ResetTransparency() | 투명도 |
| GetParent() / GetParentName() | 상위 노드 |
| GetChildObject3d(Object3DChildOption) | 하위 노드 |
| GetUDA() | 속성 정보 |
| GetGeometryProperty() | 기하 속성 |
| Move(Vector3D, Boolean) / MoveTo(Vector3D) | 이동 |
| Rotate() | 회전 |
| Transform() / ResetTransform() | 변환 |
| Rename() | 이름 변경 |
| GetStructure() | 구조 목록 |

---

# 21. BoundBox3D (경계 상자)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → VIZCoreBase → BoundBox3D

### 생성자 (8개 오버로드)
BoundBox3D(), BoundBox3D(Vector3D, Vector3D), BoundBox3D(Vertex3D, Vertex3D), BoundBox3D(Single x6) 등

### Properties (17개)
MinX/MinY/MinZ, MaxX/MaxY/MaxZ, CenterX/CenterY/CenterZ, LengthX/LengthY/LengthZ, MaxLength, Distance, Tag 등

### Methods (25개, 주요)
AddBox, Contains, IsRangeCollide, Subtract, GetCenter, GetVertexMin/Max, IsValid, Set, ToArray, ToString

---

# 22. Vector3D (3차원 벡터)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → Vector3D

### Properties: X, Y, Z

### Methods (43개, 주요)
Cross, Dot, Normalize, Length, Magnitude, Distance, AngleTo, Clone, Min, Max, PointToPoint, PointToVector, GetClosestPointOnInfiniteLine, GetIntersectionPoint, ToVertex3D

### Operators: +, -, *, /

---

# 23. CameraData (카메라 데이터)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → VIZCoreBase → CameraData

### Properties: Depth, Matrix, ModelBoundBox, ModelCenter, RotatePivot, Zoom
### Methods: ConvertToMobile, ConvertToVIZZARD

---

# 24. NoteItem (노트 아이템)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → VIZCoreBase → NoteItem

### Properties (16개)
ID, Kind, Title, Description, Position, Positions, Positions2D, ScreenPosition, ScreenDisplaySize, CameraMatrix, CameraZoom, ParentID, Selected, Visible, OverlappingItems, Tag

### Methods
UpdateText, UpdateDescription, UpdatePosition (2 오버로드), UpdateScreenDisplaySize

---

# 25. MeasureItem (측정 아이템)

**네임스페이스:** VIZCore3D.NET.Data
**상속:** Object → VIZCoreBase → MeasureItem

### Properties (8개)
ID, Kind, Title, Description, Position, Style, Selected, Visible

### Methods
UpdateText, UpdateDescription, UpdatePosition

---

# 전체 크롤링 요약

| # | 클래스 | 속성 | 메서드 | 이벤트 |
|---|---|---|---|---|
| 1 | VIZCore3DControl | ~40 | ~5 | ~4 |
| 2 | ModelManager | 30 | ~60 | 4 |
| 3 | Object3DManager | 11 | ~80 | 4 |
| 4 | ViewManager | 65 | ~90 | 17 |
| 5 | ColorManager | 1 | ~55 | 1 |
| 6 | FindManager | 0 | 9 | 0 |
| 7 | SelectionBoxManager | 2 | ~50 | 10 |
| 8 | NoteManager | 27 | 112 | 0 |
| 9 | MeasureManager | 3 | 98 | 2 |
| 10 | SectionManager | 15 | 62 | 4 |
| 11 | ReviewManager | 10 | 54 | 7 |
| 12 | DrawingMarkupManager | 7 | 8 | 0 |
| 13 | TransformManager | 6 | 59 | 3 |
| 14 | StructureManager | 0 | 37 | 0 |
| 15 | ClashManager | 4 | 24 | 2 |
| 16 | AnimationManager | 5 | 33 | 2 |
| 17 | WalkthroughManager | 26 | 16 | 0 |
| 18 | SettingManager | 0 | 6 | 0 |
| 19 | ShapeDrawingManager | 2 | 41 | 0 |
| 20 | Node | 18 | 35 | 0 |
| 21 | BoundBox3D | 17 | 25 | 0 |
| 22 | Vector3D | 3 | 43 | 0 |
| 23 | CameraData | 6 | 2 | 0 |
| 24 | NoteItem | 16 | 5 | 0 |
| 25 | MeasureItem | 8 | 3 | 0 |

**공통 상속 패턴:** Object → VIZCoreBase → [클래스] (대부분)
