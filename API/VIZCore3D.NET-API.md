# VIZCore3D.NET.dll API Reference

DLL 위치: `D:\API\VIZCore3D.NET.dll`
총 1387개 공개 타입 (VIZCore3D.NET: 638개, Aspose.Cells: 749개 번들 포함)

> **Note:** 이 DLL에는 Aspose.Cells 및 Shell32 네임스페이스가 번들되어 있으나, 본 문서는 VIZCore3D.NET.* 네임스페이스만 다룹니다.

## Namespaces (VIZCore3D.NET only)

| Namespace | Description |
|---|---|
| `VIZCore3D.NET` | Main control (VIZCore3DControl), enums |
| `VIZCore3D.NET.Controls` | UI Controls (ModelTree, Section, UDA, etc.) |
| `VIZCore3D.NET.Data` | Data classes (Node, BoundBox3D, Vector3D, enums) |
| `VIZCore3D.NET.Dialogs` | Dialog windows (~50+ dialogs) |
| `VIZCore3D.NET.Event` | Event handlers and args (~100+ types) |
| `VIZCore3D.NET.Extension.Generic` | Generic extension (DataManager, DrawingControl) |
| `VIZCore3D.NET.Extension.RobotInterface` | Robot interface (ATXManager, ManufacturingData) |
| `VIZCore3D.NET.Importer` | File importers (RevFile, Shx, Weld) |
| `VIZCore3D.NET.Interop` | Base interop (VIZCoreBase) |
| `VIZCore3D.NET.Manager` | All managers (~80+ types) |
| `VIZCore3D.NET.PrintControl` | Print controls and settings |
| `VIZCore3D.NET.ShdCore` | SHD file core (GenericFile, ModelTreeNode, NodeAttribute) |
| `VIZCore3D.NET.Utility` | Helpers (Color, License, Registry, IniFile, etc.) |

---

## VIZCore3DControl (`VIZCore3D.NET.VIZCore3DControl`)

### Constructors
- `VIZCore3DControl()`
- `VIZCore3DControl(BackgroundImage backgroundImage)`
- `VIZCore3DControl(Image backgroundImage, ImageMode mode, Color color)`

### Properties (Manager entry points)
- `AnimationManager Animation { get }`
- `AreaManager Area { get }`
- `ATXManager ATX { get }`
- `ClashManager Clash { get }`
- `DebugManager Debug { get }`
- `Drawing2DManager Drawing2D { get }`
- `FrameManager Frame { get }`
- `GenericDataManager GenericData { get }`
- `GeometryUtilityManager GeometryUtility { get }`
- `LanguageManager Language { get }`
- `LicenseManager License { get }`
- `MeshEditManager MeshEdit { get }`
- `MetadataManager Metadata { get }`
- `ModelManager Model { get }`
- `ModelTreeManager ModelTree { get }`
- `Object3DManager Object3D { get }`
- `PanoramaManager Panorama { get }`
- `PMIManager PMI { get }`
- `PrimitiveManager Primitive { get }`
- `PrintManager Print { get }`
- `Projection2DManager Projection { get }`
- `ReviewManager Review { get }`
- `SectionManager Section { get }`
- `SelectionBoxManager SelectionBox { get }`
- `SettingManager Setting { get }`
- `ShapeDrawingManager ShapeDrawing { get }`
- `ShortcutManager Shortcuts { get/set }`
- `StructureManager Structure { get }`
- `TextDrawingManager TextDrawing { get }`
- `ViewManager View { get }`
- `WalkthroughManager Walkthrough { get }`

### UI Properties
- `Image CustomCursorImage { get/set }`
- `Boolean EnableProgressForm { get/set }`, `Boolean EnableWaitForm { get/set }`
- `Boolean ModelTreeVisible { get/set }`, `Int32 ModelTreeWidth { get/set }`, `Boolean ShowModelTree { get/set }`
- `MouseControls MouseControl { get/set }`
- `ViewKind ViewMode { get/set }`
- `Panel InformationPanel { get }`, `SplitContainer SplitContainer { get }`, `StatusStrip Statusbar { get }`
- Toolbars: `ToolbarAnimation`, `ToolbarClash`, `ToolbarDrawing2D`, `ToolbarMain`, `ToolbarMeasure`, `ToolbarNote`, `ToolbarPrimitive`, `ToolbarSection`, `ToolbarSimulation`, `ToolStripContainer`

### Events
- `InitializedVIZCore3DEventHandler OnInitializedVIZCore3D`
- `ToolbarItemClickedEventHandler OnToolbarItemClicked`
- `ViewKeyDownEventHandler OnVIZCore3DKeyDown`
- `ViewKeyUpEventHandler OnVIZCore3DKeyUp`

### Methods
- `BeginUpdate()`, `EndUpdate()`, `Update()`
- `ShowProgressForm(...)`, `UpdateProgressForm(...)`, `CloseProgressForm()`
- `ShowWaitForm(...)`, `UpdateWaitForm(...)`, `CloseWaitForm()`
- `ShowSettingDialog()`, `ShowTooltip(...)`, `HideTooltip()`
- `GetEntryAssemblyFullPath()`, `GetEntryAssemblyName()`, `GetEntryAssemblyPath()`
- `StartRecording(String ffmpeg, String output)`, `StopRecording()`
- `RefreshSecuritySetup()`, `SetCustomKeyDown(Int32)`, `UserControlResize(Boolean)`

---

## ViewManager (`VIZCore3D.NET.Manager.ViewManager` : VIZCoreBase)

### Properties
- Camera: `Projections Projection { get/set }`, `Single FOV { get/set }`, `NavigationModes Navigation { get/set }`, `Single RotationAngle { get/set }`, `Axis RotationAxis { get/set }`, `Single ZoomRatio { get/set }`
- Rendering: `Boolean PhongShading`, `Boolean EnvironmentLight`, `Boolean RealtimeShadow`, `Boolean FloorShadow`, `Boolean PlaneReflection`, `Boolean SilhouetteEdge`, `Color SilhouetteEdgeColor`, `Boolean ShadingEffect`, `Single Shininess`, `Single SpecularGamma`, `Boolean AntiAliasing`, `Boolean WireBoxRenderMode`, `Color WireBoxRenderModeLineColor`
- Selection: `Color SelectionColor`, `Object3DSelectionOptions SelectionMode`, `SelectionObject3DTypes SelectionObject3DType`, `Boolean EnableSelection`, `Boolean EnableBoxSelectionFrontObjectOnly`, `Boolean EnableDoubleClick`, `Boolean EnableDoubleClickFocusAndFit`, `Boolean EnableParentSelection`, `Boolean EnableLeafAssemblySelection`, `Boolean EnableSelectionMouseRButtonUp`
- Background: `Color BackgroundColor1`, `Color BackgroundColor2`, `BackgroundModes BackgroundMode`, `Color AmbientColor`, `Color DiffuseLightColor`, `Vector3D LightDirection`
- Other: `Boolean EnableAnimation`, `Boolean EnableAutoFit`, `Boolean EnableHardwareAcceleration`, `Boolean EnableInertiaRotate`, `Boolean ViewToolbar`, `Single EdgeWidthRatio`, `Size Size { get }`, `ModelShaderKind ModelShader`, `PreSelectStyle PreSelect`
- Sub-managers: `MouseBasedObjectMoveManager MouseBasedObjectMove`, `XRayManager XRay`, `GroupSilhouetteEdgeManager GroupSilhouetteEdge`, `KeyboardBasedTransformManager KeyboardBasedTransform`, `MarineAxisManager MarineAxis`, `MessageManager Message`, `MiniViewManager MiniView`, `ModelComparisonManager ModelComparison`, `MoldLineManager MoldLine`, `OceanManager Ocean`, `ReferenceAxisManager ReferenceAxis`, `ScreenAxisRotationManager ScreenAxisRotation`, `SkyManager Sky`, `ViewToolbarManager Toolbar`, `VertexColorManager VertexColor`, `WatermarkManager Watermark`
- FilterAreaBlur: `Boolean FilterAreaBlur`, `Color FilterAreaBlurBackgroundColor`, `Single FilterAreaBlurBackgroundRatio`

### Events
- `OnViewDefaultMouseDownEvent`, `OnViewDefaultMouseUpEvent`, `OnViewDefaultMouseMoveEvent`, `OnViewDefaultMouseDoubleClickEvent`, `OnViewDefaultMouseWheelEvent`
- `OnViewMouseDoubleClickEvent`, `OnViewPreSelectLabelEvent`
- `OnViewContextMenuOpeningEvent`, `OnViewToolbarViewChangedEvent`, `OnViewToolbarViewChangingEvent`
- `OnAreaSelectionBeginEvent`, `OnAreaSelectionEndEvent`, `OnCameraStateChangedEvent`
- Drag/Drop: `OnViewDragDrop`, `OnViewDragEnter`, `OnViewDragLeave`, `OnViewDragOver`

### Methods
- Camera: `FitToView()`, `FitToView(Vertex3D)`, `FitToView(Single margin, Single screenMargin)`, `ResetView()`, `MoveCamera(CameraDirection)`, `MoveCamera(Vertex3D)`, `MoveCamera(Single x, y, z)`, `MoveCamera(Directions x, y, z)`, `MoveCenterToObject3d()`, `RotateCamera(ShipbuildingCameraDirection)`, `RotateCamera(AxisDirection, Single degree)`, `RotateCameraByAxis(...)`, `RotateCameraByScreenAxis(...)`, `SetPivotPosition(...)`, `SetCameraData(CameraData)`, `GetCameraData()`, `GetCameraEyePosition()`, `SetPerspectiveCamera(...)`
- Fly: `FlyToObject3d(List<Node>, Single zoomRatio)`, `FlyToObject3d(Single zoomRatio)`
- Capture: `CaptureImage()`, `CaptureImage(Rectangle)`, `CaptureImageToClipboard()`, `GetImage(Int32 w, Int32 h)`, `GetBackgroundRenderingImage()`, `GetNodeThumbnail(...)`
- Selection: `SelectByBox(Object3DSelectionBoxModes)`, `SelectByScreenPosition(...)`, `FromScreen(...)`
- Render: `SetRenderMode(RenderModes)`, `GetRenderMode()`, `ShowEdge(Boolean)`, `BeginBackgroundRenderingMode(...)`, `EndBackgroundRenderingMode()`
- Coordinate: `ScreenToWorld(Vertex3D, Boolean camera)`, `WorldToScreen(Vertex3D, Boolean camera)`, `DegreesToRadians(Single)`, `RadiansToDegrees(Single)`
- Zoom: `BoxZoom()`, `BoxZoom(Int32 x1,y1,x2,y2)`, `ZoomIn()`, `ZoomOut()`
- Context: `GetContextMenu(ViewContextMenuKind)`, `SetContextMenu(ViewContextMenuKind, ContextMenuStrip)`
- FilterAreaBlur: `SetFilterAreaBlurArea(...)`, `GetFilterAreaBlurArea(...)`, `ReverseFilterAreaBlur()`
- Mouse: `SetCustomMouseDown(...)`, `SetCustomMouseUp(...)`, `SetCustomMouseMove(...)`, `SetCustomMouseDoubleClick(...)`, `SetCustomMouseWheel(...)`, `SetMouseInputPreset(...)`, `GetMouseInputPreset()`
- SilhouetteEdge: `ShowObjectsSilhouetteEdge(List<Node>, Color)`, `ClearObjectsSilhouetteEdge(...)`

---

## ModelManager (`VIZCore3D.NET.Manager.ModelManager` : VIZCoreBase)

### Properties
- `BoundBox3D BoundBox { get }`, `Int32 Count { get }`, `Int32 MeshCount { get }`, `Boolean ModelDataChanged { get }`
- `Boolean EnableBody { get/set }`, `Boolean GenerateEdgeData { get/set }`, `Boolean LoadEdgeData { get/set }`
- `Boolean AllowDuplicateModel { get/set }`, `Boolean BodyToPart { get/set }`
- `Boolean EnableModelDatabaseAuto`, `Boolean EnableModelDatabaseUDA`, `Boolean EnableUndoRedo`
- `Boolean RemoveNodeNameSlashOption`, `Boolean UncheckToUnload`
- `String OpenFilter`, `String AddFilter`, `String SaveFilter`, `String SaveFilterVIZ`, `String SaveFilterVIZXML`, `String ExportFilter`
- `MergeStructureModes OpenMergeStructureMode`, `MergeStructureModes SaveMergeStructureMode`
- `PrimitiveDataReadWriteOption PrimitiveDataReadWrite`, `ExportVIZXMLToVIZOptions VIZXMLtoVIZOption`
- `SecurityManager Security`, `SpaceSearchManager SpaceSearch`

### Events
- `OnModelOpenedEvent`, `OnModelClosedEvent`, `OnModelProgressChangedEvent`, `OnStreamProgressChangedEvent`

### Methods
- Open: `Open(String file)`, `Open(String file, String password)`, `OpenFileDialog()`, `OpenStream(StreamData)`, `OpenUri(String)`
- Add: `Add(String[] files)`, `Add(List<String> files, Boolean updateData)`, `AddFileDialog()`, `AddStream(...)`, `AddStreamFileDialog()`
- Append: `Append(String[] files)`, `Append(List<String> files, Boolean updateData)`, `AppendFileDialog()`, `AppendStream(...)`
- Close: `Close()`
- Save: `SaveVIZ(String)`, `SaveVIZXML(String)`, `SaveAsVIZ(String)`, `SaveAsVIZXML(String)`, `SaveDuplicate(...)`, `SaveFileDialog()`, `SaveAsFileDialog()`
- Export: `ExportVIZ(...)`, `ExportVIZW(...)`, `ExportVIZM(...)`, `ExportVIZXML(...)`, `ExportIdtf(...)`, `ExportObj(...)`, `ExportU3D(...)`, `ExportSTL(...)`, `ExportNode(...)`, `ExportNodes(...)`, `ExportGrid(...)`, `ExportStructureDialog()`, `ExportModelDialog()`, `ExportSimplifiedModel(...)`, `ExportAttribute(...)`, `ExportModelStructureDatabase(...)`
- Convert: `ConvertToVIZ(...)`, `ConvertToVIZW(...)`, `ConvertToVIZWithAttribute(...)`, `ConvertFileDialog(...)`
- Query: `IsOpen()`, `IsOpen(String)`, `IsOpenByName(String, CompareOption)`, `Contains(String, CompareOption)`, `GetModelInformation()`, `GetModelBoundBox(String)` (static), `GetModelStructure(String, Boolean)` (static), `GetModelThumbnail(...)`, `GetModelNodeThumbnail(...)`
- Other: `NewEmptyModel(String name)`, `RebuildBoundingBox(...)`, `MergeSingleNode(...)`, `MergeToVIZ(...)`, `RemoveNodes(...)`, `SetModelMatrix(Single[])`, `BeginStream()`, `EndStream()`

---

## Object3DManager (`VIZCore3D.NET.Manager.Object3DManager` : VIZCoreBase)

### Properties (Sub-managers)
- `ColorManager Color`, `FindManager Find`, `TransformManager Transform`, `UDAManager UDA`
- `DisassemblyManager Disassembly`, `GeometryPropertyManager GeometryProperty`, `GroupManager Group`
- `LockedHiddenManager LockedHidden`, `MaterialManager Material`, `Object3DPrimitiviveManager Primitivive`
- `Boolean AllowDeleteObjects { get/set }`

### Events
- `OnObject3DSelected`, `OnObject3DSelecting`, `OnObject3DVisibleChangedEvent`, `OnObject3DRemoved`

### Methods
- Query: `FromFilter(Object3dFilter)`, `FromDepth(Int32)`, `FromIndex(Int32)`, `FromZone(BoundBox3D, BoundBoxSearchOption, Boolean)`, `FromScreen(...)`, `GetNodes(String name)`, `GetNodes(List<String>, Boolean fullMatch, Boolean assemblyOnly)`, `GetNodeCount()`, `GetNodeKind(Int32)`, `GetNodePath(Int32)`, `GetNodeNameMap(...)`, `GetNodePathMap()`, `GetNodeStructure(Int32, Boolean)`, `GetSelectedNodes(Object3dFilter)`, `GetPartialNode(...)`, `GetChildObject3d(...)`, `GetParentIndex(Int32)`, `GetSiblingIndex(Int32)`
- Select: `Select(List<Node>, Boolean selection, Boolean pivot)`, `Select(Object3dSelectionModes)`, `SelectByBox(Object3DSelectionBoxModes)`, `SelectByScreenPosition(Int32 x, Int32 y, Boolean append)`, `HasSelectedObjects()`, `GetSelectedObjectVisibleStatus()`
- Visibility: `Show(List<Node>, Boolean)`, `Show(Object3DKind, Boolean)`, `Show(String keyword, Boolean fullMatch, Boolean visible)`
- Edit: `Delete(List<Node>)`, `DeleteSelectedObject3D(Boolean alert)`, `Rename(Int32 index, String name)`, `ReplaceName(String, String)`, `CopyNodes(...)`, `DuplicateNode(...)`, `MergeAssembly(...)`, `SplitObject(...)`, `SplitObjects(...)`
- BoundBox: `GetBoundBox(List<Node>, Boolean visibleOnly)`, `GetCenter(List<Node>, Boolean visibleOnly)`
- HitTest: `HitTest(Int32 x, Int32 y)`, `GetObjectByScreenPosition(Int32 x, Int32 y)`
- Other: `CopyNodeNameToClipboard(Object3dFilter)`, `RemoveNodeWithoutBody(...)`, `RemoveBodyWithoutShape()`, `RemoveObjectsWithDuplicateNames()`, `LockObjects(...)`, `UpdateNodePath(...)`, `ShowSearchForSpaceDialog()`

---

## Node (`VIZCore3D.NET.Data.Node` : VIZCoreBase)

### Constructor
- `Node()`, `Node(Int32 entityID, Int32 index)` (VIZCore3DX.NET version)

### Properties
- `Int32 Index`, `Int32 ID`, `String NodeName`, `String NodePath`, `NodeKind Kind`
- `Int32 Depth`, `Int32 ChildCount`, `Int32 ParentIndex`
- `Boolean Selected`, `Boolean Visible`
- `Boolean LockedHidden`, `Boolean ModelTreeLocked`, `Boolean UnloadedNode`, `Boolean XmlNode`, `Boolean FileNode`
- `String FileLink`, `String NodeLink`
- `DataProcessingModes DataProcessingMode`

### Methods
- `FillData()`, `IsValid()`, `GetBoundBox(Boolean visibleOnly)`, `GetBoundBoxAABB()`, `GetCenter()`
- `GetParent(Boolean includeNodePath)`, `GetParentName()`, `GetStructure()`, `GetChildObject3d(Object3DChildOption)`
- `Move(Single x,y,z, Boolean zeroBase)`, `MoveTo(Single x,y,z)`, `Rotate(Single x,y,z, Boolean zeroBase, Boolean eachObject)`, `Transform(Matrix3D, Boolean zeroBase)`, `ResetTransform()`
- `SetColor(Color)`, `ResetColor()`, `SetTransparency(Int32)`, `ResetTransparency()`
- `Rename(String name, Boolean rebuildTree)`, `GetUDA()`, `GetColor()`, `GetFacet()`, `GetGeometryProperty(Boolean)`
- `CopyNodeNameToClipboard()`, `SplitNodeName(String)`, `GetValidFileName(String)`, `UpdateNodePath()`

---

## MeasureManager (`VIZCore3D.NET.Manager.MeasureManager` : VIZCoreBase)

### Properties
- `List<MeasureItem> Items { get }`, `Boolean RepeatMode { get/set }`, `Boolean Visible { get/set }`

### Events
- `OnAddMeasureEvent`, `OnMeasureIntersectionPointEvent`

### Methods
- Basic: `AddBasicPosition()`, `AddBasicDistance()`, `AddBasicAngle()`
- Distance: `AddDistance()`, `AddDistanceAxialDirectionX/Y/Z()`, `AddDistanceAxialDirectionXYZ()`, `AddDistanceContinuous()`, `AddDistanceContinuousAxialDirectionX/Y/Z()`, `AddDistanceMinimum()`, `AddDistanceParallelPlane()`, `AddDistanceBOP()`, `AddDistanceCOP()`, `AddDistancePointToMultiPoint()`, `AddDistancePointToPointByCustomLineAxis()`
- Other: `AddAngle()`, `AddArea()`, `AddMeasure()`, `AddBoundBox(...)`, `AddBoundBoxByPlane()`
- Circle: `Add3PointCircleRadius()`, `AddCylinderCircleRadius()`, `AddCylinderCylinderAxisCrossPoint()`
- Sphere: `AddSphereCenter()`, `AddSphereRadius()`
- ProjectedArea: `AddProjectedArea(Planes)`, `AddProjectedAreaByPickSurface()`
- Custom (programmatic): `AddCustomDistance(Vertex3D, Vertex3D)`, `AddCustomAxisDistance(Axis, Vertex3D, Vertex3D)`, `AddCustomPosition(Vertex3D)`, `AddCustomLinkedDistance(List<Vertex3D>)`, `AddCustomLinkedArea(List<Vertex3D>)`, `AddCustomBoundBox(List<Int32>)`, `AddCustomMinimumDistanceNodeToNode(...)`, `AddCustomMultiPointDistance(...)`
- Manage: `Delete()`, `Delete(Int32)`, `Delete(List<MeasureItem>)`, `Clear()`, `Select(Boolean)`, `Select(Int32, Boolean, Boolean, Boolean)`, `Show(Boolean)`, `Show(Int32, Boolean)`
- Style: `GetStyle()`, `SetStyle(MeasureStyle)`, `ShowStyleDialog(List<MeasureItem>)`, `ExportJson(String)`

---

## NoteManager (`VIZCore3D.NET.Manager.NoteManager` : VIZCoreBase)

### Properties
- `List<NoteItem> Items { get }`, `Boolean Visible { get/set }`
- Style: `Color ArrowColor`, `Int32 ArrowWidth`, `Color BackgroundColor`, `Boolean BackgroudTransparent`, `Color FontColor`, `FontSizeKind FontSize`, `Boolean FontBold`, `Color LineColor`, `Int32 LineWidth`, `Color TextBoxLineColor`, `NoteTextHorizontalAlignment HorizontalAlignment`, `LinkArrowTailToTextKind LinkArrowTailToText`
- Symbol: `Boolean UseSymbol`, `Color SymbolBackgroundColor`, `Color SymbolFontColor`, `Boolean SymbolFontBold`, `FontSizeKind SymbolFontSize`, `SymbolPositionKind SymbolPosition`, `Int32 SymbolSize`, `Vertex3D SymbolTextOffset`
- Surface3D: `Single Surface3DNoteFontHeight`, `FontSizeKind Surface3DNoteFontSize`, `SurfaceNoteDefaultData SurfaceNoteDefaultValue`
- `Boolean UseTextBox`, `Boolean EnableFontTextureCache`

### Methods
- Add 2D: `AddNote2D(String text)`, `AddNote2D(String text, Single x, Single y)`, `AddNote2D(String text, PointF, NoteStyle, Object tag)`, `AddNote2D(MultiColorText, ...)`, `AddNote2DDialog()`
- Add 3D: `AddNote3D(String text)`, `AddNote3D(String text, Vertex3D)`, `AddNote3D(String, Vertex3D, NoteStyle, Object tag)`, `AddNote3D(MultiColorText, ...)`, `AddNote3DDialog()`
- Add Surface: `AddNoteSurface(String text)`, `AddNoteSurface(String, Vertex3D, Vertex3D)`, `AddNoteSurface(String, Vertex3D, Vertex3D, NoteStyle, Object tag)`, `AddNoteSurfaceDialog()`, `AddNoteSurfacePickModel(...)`, `AddSurfaceTextObjectNote(...)`, `Add3DNoteSurfaceDialog(...)`
- Manage: `Delete()`, `Delete(Int32)`, `Delete(NoteKind)`, `Clear()`, `Show(Boolean)`, `Show(List<Int32>, Boolean)`, `ShowByKind(NoteKind, Boolean)`, `EditNoteText(Int32, String)`, `EditNoteTextDialog(NoteItem)`
- Query: `GetItem(Int32)`, `GetNoteItems()`, `GetSelectedItems()`, `GetVisibleItems()`, `GetID()`
- Style: `GetStyle()`, `SetStyle(NoteStyle)`, `ShowStyleDialog(List<NoteItem>)`, `ExportJson(String)`

---

## SectionManager (`VIZCore3D.NET.Manager.SectionManager` : VIZCoreBase)

### Properties
- `List<Section> Sections { get }`, `Section SelectedItem { get }`
- `Boolean ShowSectionLine`, `Boolean ShowSectionLineColor`, `Color SectionLineColor`, `Boolean ShowSectionPlane`, `Boolean ShowSectionFill`, `Boolean ShowSectionFillPlaneColor`, `Color SectionFillPlaneColor`
- `ClippingTypes Clipping`, `Boolean MoveSectionByFrameGrid`
- `Boolean EnableAsyncSectionGeomery`, `Boolean EnableSectionPlaneRotationXY/YZ/ZX`

### Events
- `OnSectionEvent`, `OnSectionHandleEvent`, `OnSectionBeforeAddEvent`, `OnSectionAfterAddEvent`

### Methods
- Add: `Add(Boolean partSection, Axis direction)`, `Add(Boolean partSection, Boolean visibleOthers, Axis direction)`, `AddBox(Boolean partSection, Single margine)`, `AddInBox(Boolean plane6)`
- Manage: `Delete()`, `Delete(Int32)`, `Delete(Section)`, `DeleteAll()`, `Clear()`, `Deselect()`
- Enable: `Enable(Boolean)`, `Enable(Int32, Boolean)`, `Enable(Section, Boolean)`, `EnableSectionPlaneRotation(...)`
- Geometry: `Align(AlignTypes)`, `ExportVIZ(Int32, String, Boolean)`, `GetSectionGeometryPartProperty(...)`, `GetSectionGeometryProperty(...)`
- Show/Select: `Show(Boolean)`, `Show(Int32, Boolean)`, `Select(Section)`, `Select(Int32)`
- Comment: `AddComment(...)`, `DeleteComment(...)`, `ClearComment(...)`

---

## ReviewManager, SelectionBoxManager, FindManager, TransformManager

### ReviewManager
- `List<ReviewItem> Items { get }`
- Methods: `Clear()`, `Delete()`, `Delete(Int32)`, `GetItem(Int32)`, `Select(Int32, Boolean)`, `Show(Boolean)`, `UpdateText(Int32, String)`

### SelectionBoxManager
- Methods: `Clear()`, `GetGroup()`, `Grouping(List<Int32>, Axis)`, `Ungroup()`
- Events: `OnSelectionBoxClearedEvent`, `OnSelectionBoxDeletedEvent`, `OnSelectionBoxDividedEvent`, `OnSelectionBoxMergedEvent`, `OnSelectionBoxGroupItemResizedEvent`

### FindManager
- Methods: `QuickSearch(String name, Boolean fullMatch)`, `QuickSearch(List<String> keyword, Boolean joinCondition, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)`, `ShowQuickSearchDialog()`

### TransformManager
- Events: `OnHandleDragFinishedEvent`
- Methods: `Move(List<Node>, Single x,y,z, Boolean zeroBase)`, `MoveTo(List<Node>, Single x,y,z)`, `MoveTo(List<Node>, Vertex3D)`, `Rotate(Single x,y,z, Boolean zeroBase)`, `Transform(List<Node>, Matrix3D, Boolean zeroBase)`, `RestoreTransform()`, `RestoreTransformAll()`, `MoveDialog()`, `RotateDialog()`

---

## ColorManager (`VIZCore3D.NET.Manager.ColorManager` : VIZCoreBase)

### Events
- `OnColorChangedEvent`

### Methods
- Get: `GetColor()`, `GetColor(Node)`, `GetAlpha()`, `GetTransparency()`
- Set: `SetColor(Color)`, `SetColor(List<Node>, Color)`, `SetAlpha(Int32)`, `SetAlpha(List<Node>, Int32)`, `SetTransparency(Int32)`, `SetTransparency(List<Node>, Int32)`, `SetColorAndAlpha(...)`, `SetColorAndTransparency(...)`
- Visible: `SetVisibleObjectsColor(Color)`, `SetVisibleObjectsAlpha(Int32)`, `SetVisibleObjectsTransparency(Int32)`, `SetVisibleObjectsColorAndAlpha(...)`, `SetVisibleObjectsColorAndTransparency(...)`
- Restore: `Restore()`, `RestoreAll()`, `RestoreColor()`, `RestoreColorAll()`, `RestoreAlpha()`, `RestoreAlphaAll()`, `RestoreTransparency()`, `RestoreTransparencyAll()`
- Dialog: `ChangeColorDialog()`, `ChangeAlphaDialog()`, `ChangeTransparencyDialog()`

---

## LicenseManager (`VIZCore3D.NET.Manager.LicenseManager` : VIZCoreBase)

### Properties
- `DateTime AuthenticationTime { get }`, `LicenseMethods LicenseMethod { get }`, `Products Product { get }`

### Methods
- `LicenseFile(String path)`, `LicenseFile(String path, Products product)`
- `LicenseServer(String ip, Int32 port)`, `LicenseServer(String ip, Int32 port, Products product)`
- `IsAuthentication() → Boolean`
- `ReconnectServer() → LicenseResults`
- `GetLicenseServerCurrentStatus()`, `GetLicenseServerProducts()`

---

## UDAManager (`VIZCore3D.NET.Manager.UDAManager` : VIZCoreBase)

### Properties
- `List<String> Keys { get }`

### Methods
- Query: `FromIndex(Int32, Boolean bottomUp) → Dictionary`, `GetNodes(String key, String val)`, `GetNodes(String key, String val, Boolean valueFullMatch)`, `GetValues(String key)`, `GetValueNodes(String key)`, `HasKey(Int32, String) → Boolean`, `ContainsNode(...)`
- Modify: `Add(Int32, String key, String val, Boolean recursive)`, `Add(String key, String val, Boolean recursive)`, `Update(Int32, String key, String val, Boolean recursive)`, `UpdateKey(Int32, String oldKey, String newKey, Boolean recursive)`, `Delete(Int32, String key, Boolean recursive)`, `Remove(String key)`, `Clear()`
- UI: `ShowUDADialog()`, `ShowUDATreeDialog()`, `GetUDAControl()`, `GetUDATreeControl()`, `ShowDataToUDADialog(Int32)`

---

## FrameManager (`VIZCore3D.NET.Manager.FrameManager` : VIZCoreBase)

### Properties
- `Boolean HasFrame`, `Boolean Visible`, `String Filter`
- Planes: `Boolean XYPlane`, `Boolean YZPlane`, `Boolean ZXPlane`
- Display: `Boolean ShowNumber`, `Boolean ShowNumberAllStep`, `Boolean ShowEvenNumber`, `Boolean ShowOddNumber`, `Boolean ShowCustomSize`, `Boolean BringToFront`, `Boolean Resizable`, `Color ForeColor`, `Boolean AutoFitSectionBox`
- Section Lines: `Boolean ElevationLine`, `Boolean PlanLine`, `Boolean SectionLine`
- Label prefix per axis: `XAxisFrameIDPrefix`, `XAxisFramePositionPrefix`, `XAxisLabelAsPosition`, etc.

### Methods
- `Open(String file)`, `OpenFileDialog()`, `OpenStream(Byte[])`, `OpenUri(String)`
- `GetGridItems(Axis)`, `GetPosition(Axis, String)`, `GetSnap(Axis, Single)`, `GetSnapString(Axis, Single)`, `GetFrame(Vertex3D)`
- `AddGridLine(Axis, Int32, Single)`, `UpdateGridAxisName(Axis, String)`
- `ReDraw()`, `Clear()`, `BeginUpdate()`, `EndUpdate()`
- Export: `ExportJson(String)`, `ExportXml(String)`, `ExportJsonDialog()`, `ExportXmlDialog()`

---

## UserViewManager (`VIZCore3D.NET.Manager.UserViewManager` : VIZCoreBase)

### Methods
- `Add(String title, String description) → Int32`
- `GetList(Boolean includeTreeNode)`, `GetItem(Int32)`, `Select(Int32, Boolean animation)`
- `GetUserViewImage(Int32)`, `SetUserViewImage(Int32, Int32, Int32, Boolean, Boolean)`
- `Clear()`, `ExportJson(String)`, `ShowUserViewDialog()`, `GetUserViewControl()`

---

## Other Managers

### XRayManager
- `Boolean Enable`, `XRayColorTypes ColorType`, `SelectionObject3DTypes SelectionObject3DType`
- `Select(List<Node>, Boolean, Boolean)`, `Clear()`, `GetSelectedNode()`

### MouseBasedObjectMoveManager
- `EnableMode(Boolean, MovingOptions)`, `AddMove(List<Node>, Boolean grip)`, `ClearMove()`, `UpdateMove(Int32 x, Int32 y)`
- `SetMovingRange(BoundBox3D)`, `SetCustomPlane(Vertex3D, Vertex3D)`, `EnableCustomPlane(Boolean)`
- Events: `OnMouseDownEvent`, `OnMouseUpEvent`, `OnMouseMoveEvent`, `OnMouseDoubleClickEvent`

### LockedHiddenManager
- `Add(List<Node>)`, `Delete(List<Node>)`, `Clear()`, `List()`

### SettingManager
- `Load()`, `Load(String)`, `LoadDialog()`, `Export()`, `Export(String)`, `ExportDialog()`

### ModelTreeManager
- `Expand(Node)`, `Collapse(Node)`, `GetContextMenu(ModelTreeContextMenuKind)`, `SetContextMenu(...)`
- Events: `OnModelTreeMouseDownEvent`, `OnModelTreeMouseUpEvent`

### AnimationManager, ClashManager, Drawing2DManager, PrimitiveManager, SimulationManager, WalkthroughManager, etc.
- (These are additional managers available via VIZCore3DControl properties - use reflection for detailed API)

---

## Key Data Classes

### BoundBox3D
- Constructors: `BoundBox3D()`, `BoundBox3D(Vertex3D min, Vertex3D max)`, `BoundBox3D(Single x1,y1,z1, x2,y2,z2)`, `BoundBox3D(Vertex3D center, Single xLen, yLen, zLen)`, etc.
- Properties: `MinX/Y/Z`, `MaxX/Y/Z`, `CenterX/Y/Z`, `LengthX/Y/Z`, `MaxLength`, `Distance`, `ResetData`, `Tag`
- Methods: `GetCenter()`, `GetVertexMin/Max()`, `AddBox(BoundBox3D)`, `Contains(Vertex3D)`, `IsValid()`, `IsReasonable()`, `IsRangeCollide(BoundBox3D, Single)`, `Subtract(BoundBox3D)`, `Equals(BoundBox3D, Boolean)`, `ToArray()`, `ToList()`, `ToString()`

### Vector3D
- Constructors: `Vector3D()`, `Vector3D(Single x,y,z)`, `Vector3D(Vertex3D)`, `Vector3D(Single[])`
- Properties: `Single X/Y/Z`
- Methods: `Length()`, `Magnitude()`, `Normalize()`, `GetNormalized()`, `Cross(Vector3D)`, `Dot(Vector3D)`, `Distance(Vector3D)`, `AngleTo(Vector3D)`, `Equal(Vector3D)`, `IsZero()`, `Clone()`, `SetZero()`, `ToVertex3D()`, `PointToPoint(...)`, `PointToVector(...)`, `Max(...)`, `Min(...)`, `BuildAxis(...)`

### CameraData
- Properties: `Single[] Matrix`, `Single Zoom`, `Single Depth`, `BoundBox3D ModelBoundBox`, `Vertex3D ModelCenter`, `Vertex3D RotatePivot`
- Methods: `ConvertToMobile()`, `ConvertToVIZZARD()`

### SelectionBox
- Properties: `Int32 ID`, `Int32 GroupId`, `String Title`, `String Label`, `BoundBox3D BoundBox`, `Vertex3D MinPoint/MaxPoint`, `Color FaceColor/LineColor/FontColor`, `SelectionBoxFontSize FontSize`, `Boolean Show`
- Methods: `ExportVIZ(String, Boolean, Boolean)`, `GetObject3D(BoundBoxSearchOption, Boolean)`, `Update()`

### Section
- Properties: `Int32 ID`, `String Title`, `SectionTypes SectionType`, `BoundBox3D BoundBox`, `List<SectionPlane> Planes`, `Boolean Visible`
- Methods: `ExportVIZ(String, Boolean)`, `GetObject3D(BoundBoxSearchOption)`

### NoteItem
- Properties: `Int32 ID`, `String Title`, `String Description`, `NoteKind Kind`, `Boolean Selected/Visible`, `PointF ScreenPosition`, `SizeF ScreenDisplaySize`, `Int32 ParentID`, `Object Tag`
- Methods: `UpdateText(String)`, `UpdateDescription(String)`, `UpdatePosition(...)`

### MeasureItem
- Properties: `Int32 ID`, `String Title`, `String Description`, `ReviewKind Kind`, `Boolean Selected/Visible`, `MeasureStyle Style`, `List<ReviewPosition> Position`
- Methods: `UpdateText(String)`, `UpdateDescription(String)`, `UpdatePosition(...)`

### ReviewItem
- Properties: `Int32 ID`, `String Title`, `String Description`, `ReviewKind Kind`, `Boolean Selected/Visible`, `Int32 ParentID`, `List<ReviewPosition> Position`

### Object3DProperty
- Properties: `String PartName`, `String AssemblyPath`, `Vertex3D CenterPoint/MassCenterPoint/MinPoint/MaxPoint`, `String Volume/SurfaceArea/Mass/Weight/Density`, `SizeToAxis SizeAxis`
- Methods: `GetBoundBox()`, `SetDensity(Single)`

### SettingItems
- (Extensive: ~120+ properties for backgrounds, toolbars, rendering, sections, frames, avatars, drawing2D, etc.)

### ModelInformation
- `Int32 NodeCount`, `AssemblyNodeCount`, `PartNodeCount`, `BodyNodeCount`, `MeshCount`, `SelectedNodeCount`, `SelectedTopNodeCount`, `LockedNodeCount`, `UnloadNodeCount`, `LinkNodeCount`, `XmlNodeCount`
- `Vertex3D MinBBox/MaxBBox`, `SizeToAxis LengthBBox`

---

## Key Enums

```
enum NodeKind: ASSEMBLY(0), PART(1), BODY(2), BODYSET(3), UNKNOWN(4)
enum NodeFilterKind: ASSEMBLY(0), PART(1), BODY(2), ALL(3)
enum Object3DKind: ALL(0), SELECTED(1), UNSELECTED(2), VISIBLE(3), HIDDEN(4)
enum Object3dFilter: ROOT(0), FILE(1), ALL(2), PART(3), SELECTED_TOP(4), SELECTED_ALL(5), SELECTED_ALL_INCLUDE_BODY(6), LOCKED_HIDDEN(7), VISIBLE_PART(8), HIDDEN_NODE(9), SELECTED_PART(10), LEAF_ASSEMBLY(11), PARENT_LEAF_ASSEMBLY(12), ASSEMBLY(13), ALL_INCLUDE_BODY(14), VISIBLE_BODY(15)
enum Object3dSelectionModes: SELECT_ALL(0), DESELECT_ALL(1), INVERT_SELECTION(2)
enum RenderModes: WIRE(0), FLAT(1), SMOOTH(2), EDGE(3), SMOOTH_EDGE(4), HIDDEN_LINE_REMOVAL(5), DASH_LINE(6)
enum Projections: Perspective(0), Orthographic(1)
enum CameraDirection: ISO_PLUS(0), ISO_MINUS(1), X_PLUS(2), X_MINUS(3), Y_PLUS(4), Y_MINUS(5), Z_PLUS(6), Z_MINUS(7)
enum NavigationModes: PAN(0), ROTATE(1), ORBIT(2), WALK(3), FLIGHT(4)
enum MeasureKind: BASIC_POSITION(0), BASIC_DISTANCE(1), BASIC_ANGLE(2), MEASURE(3), DISTANCE(4), ..., CIRCLE_CYLINDER_RADIUS(28)
enum NoteKind: UNKNOWN(0), SURFACE(1), THREE_D(2), TWO_D(3), SURFACE_TEXT(4)
enum Products: AUTO(0), VIZZARD_STANDARD(4), VIZZARD_MANAGER(5), VIZCORE3D_STANDARD(23), VIZCORE3D_MANAGER(24), VIZCore3DdotNET(67), VIZCORE3DPlus_NET(75)
enum LicenseResults: NONE(0), SUCCESS(1), ..., WRONG_PC_DATE(24)
enum LicenseMethods: NONE(0), FILE(1), SERVER(2), CODE(3)
enum ModelProgressModes: READ(0), WRITE(1), MERGE(2)
enum BackgroundModes: (gradient, solid, etc.)
enum MouseControls: NONE(0), Wheel(1), Down_Left(2), Down_Right(4), Down_Middle(8), Up_Left(16), Up_Right(32), Up_Middle(64), DoubleClick_Left(128), Move(1024)
```

---

## Additional Namespaces (Summary)

### VIZCore3D.NET.Dialogs (~50+ dialog classes)
AboutDialog, AddNodeDialog, AlphaDialog, EditNoteDialog, ExportStructureDialog, LicenseDialog, MoveObjectDialog, PositionDialog, ProgressDialog, RotateObjectDialog, SearchNodeBuiltinDialog, SectionDialog, SectionProjectionDialog, StructureBrowserDialog, SurfaceNoteDialog, UDAItemDialog, UserViewDialog, WaitDialog, and many more.

### VIZCore3D.NET.Event (~100+ event types)
All event handlers and args for model, view, object3D, section, review, selection box, drawing2D, animation, avatar, mesh edit, etc.

### VIZCore3D.NET.Extension.Generic
GenericDataManager, GenericDrawingControl, GenericDrawingDialog, GenericFileControl, GenericStructureControl, GenericAttributeControl, GenericBevelText, GenericContour, GenericItem, GenericString

### VIZCore3D.NET.Extension.RobotInterface
ATXManager, ATXModel, ManufacturingData, PanelObject, SegmentPoint, GroupCodes(enum)

### VIZCore3D.NET.Importer
RevFileAnalyzer, RevFileAnalysisResult, RevFileNode, ShxAttribute, ShxAttributeModelNode, ShxWdl, ShxWdlJLData, WeldingKind/PostureKind/LineKind/ShapeKind (enums)

### VIZCore3D.NET.ShdCore
GenericFile, Header, ModelTreeNode, ModelTreeNodeKind(enum), NodeAttribute, StructureManager, TOCItem, _CFContentsType(enum), _PropertyType(enum)

### VIZCore3D.NET.Utility
AngleFormatHelper, ColorBrewerPalettesHelper, ColorHelper, ColorPaletteHelper, CursorHelper, ExplorerHelper, IniFile, IniSection, IniValue(struct), LicenseHelper, PaletteColor, RegistryHelper, ReviewHelper, SecurityHelper, TypeConversionHelper

### VIZCore3D.NET.PrintControl
PrintDocumentComponent, PrintDocumentControl, PrintDocumentForm, PrintDocumentSettings, PageOrientation(enum), TextAlignment(enum), TextPlacement(enum)
