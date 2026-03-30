# VIZCore3DX.NET.dll API Reference

DLL: `VIZCore3DX.NET.dll`
373 public types, 6 namespaces

## Namespaces

| Namespace | Description |
|---|---|
| `VIZCore3DX.NET` | Main control class (VIZCore3DXControl), background/mouse enums |
| `VIZCore3DX.NET.Controls` | UI controls (ViewControl, ModelTreeControl, CoreControl, etc.) |
| `VIZCore3DX.NET.Manager` | Manager classes (ViewManager, ModelManager, Object3DManager, etc.) |
| `VIZCore3DX.NET.Data` | Data classes and enums (Node, BoundBox3D, Vector3D, Section, etc.) |
| `VIZCore3DX.NET.Event` | Event manager and event handler delegates |
| `VIZCore3DX.NET.Interop` | Interop base class (VIZCoreBase) |

---

## VIZCore3DXControl (`VIZCore3DX.NET.VIZCore3DXControl`)

Main entry-point UserControl. Place on a WinForms Form to use the 3D viewer.

Base: `System.Windows.Forms.UserControl`

### Constructor
- `VIZCore3DXControl()`

### Manager Properties

| Property | Type | Description |
|---|---|---|
| `Animation` | `AnimationManager` | Animation manager |
| `Area` | `AreaManager` | Area manager |
| `Clash` | `ClashManager` | Clash detection manager |
| `Debug` | `DebugManager` | Debug manager |
| `Frame` | `FrameManager` | Frame/grid manager |
| `GeometryUtility` | `GeometryUtilityManager` | Geometry utility manager |
| `Language` | `LanguageManager` | Language manager |
| `License` | `LicenseManager` | License manager |
| `Measure` | `MeasureManager` | Measure manager (direct) |
| `MeshEdit` | `MeshEditManager` | Mesh edit manager |
| `Metadata` | `MetadataManager` | Metadata manager |
| `Model` | `ModelManager` | Model I/O manager |
| `ModelTree` | `ModelTreeManager` | Model tree UI manager |
| `Note` | `NoteManager` | Note manager (direct) |
| `Object3D` | `Object3DManager` | 3D object manager |
| `PMI` | `PMIManager` | PMI manager |
| `Primitive` | `PrimitiveManager` | Primitive geometry manager |
| `Print` | `PrintManager` | Print manager |
| `Projection` | `Projection2DManager` | 2D projection manager |
| `Review` | `ReviewManager` | Review manager |
| `Section` | `SectionManager` | Section/clipping manager |
| `SelectionBox` | `SelectionBoxManager` | Selection box manager |
| `Setting` | `SettingManager` | Setting manager |
| `ShapeDrawing` | `ShapeDrawingManager` | Shape drawing manager |
| `Shortcuts` | `ShortcutManager` | Keyboard shortcut manager |
| `Sketch` | `SketchManager` | Sketch manager |
| `Snapshot` | `SnapshotManager` | Snapshot/user view manager |
| `Structure` | `StructureManager` | Node structure manager |
| `TextDrawing` | `TextDrawingManager` | Text drawing manager |
| `View` | `ViewManager` | View/camera manager |
| `Walkthrough` | `WalkthroughManager` | Walkthrough manager |

### UI Properties
- `Image CustomCursorImage { get/set }` -- Custom cursor image
- `Boolean EnableProgressForm { get/set }` -- Enable built-in progress form
- `Boolean EnableWaitForm { get/set }` -- Enable built-in wait form
- `Panel InformationPanel { get }` -- Information panel
- `MouseControls MouseControl { get/set }` -- Mouse control flags
- `StatusStrip Statusbar { get }` -- Status bar control
- `Boolean TabSnapshotEnabled { get/set }` -- Tab snapshot enabled
- `ToolStrip ToolbarAnimation { get }` -- Animation toolbar
- `ToolStrip ToolbarClash { get }` -- Clash toolbar
- `ToolStrip ToolbarMain { get }` -- Main toolbar
- `ToolStrip ToolbarMeasure { get }` -- Measure toolbar
- `ToolStrip ToolbarNote { get }` -- Note toolbar
- `ToolStrip ToolbarPrimitive { get }` -- Primitive toolbar
- `ToolStrip ToolbarSection { get }` -- Section toolbar
- `ToolStrip ToolbarSimulation { get }` -- Simulation toolbar
- `ToolStrip ToolbarSnapshot { get }` -- Snapshot toolbar
- `ToolStripContainer ToolStripContainer { get }` -- ToolStrip container
- `String VIZCore3DXVersion { get }` -- VIZCore3DX version string

### Events
- `InitializedVIZCore3DXEventHandler OnInitializedVIZCore3DX` -- Fired after initialization
- `ToolbarItemClickedEventHandler OnToolbarItemClicked` -- Toolbar item clicked
- `ViewKeyDownEventHandler OnVIZCore3DXKeyDown` -- Key down in view
- `ViewKeyUpEventHandler OnVIZCore3DXKeyUp` -- Key up in view

### Methods

#### Initialization
- `Void InitializeControl()` -- Initialize control

#### Rendering
- `Void BeginUpdate()` -- Begin batch update (suppress rendering)
- `Void EndUpdate()` -- End batch update (resume rendering)
- `Void Update()` -- Force update/redraw

#### Progress / Wait Forms
- `Void ShowProgressForm()` -- Show progress form
- `Void ShowProgressForm(String caption, String description)` -- Show progress form with caption
- `Void UpdateProgressForm(String caption, String description, Int32 value)` -- Update progress
- `Void UpdateProgressForm(String caption, String description)` -- Update progress text
- `Void UpdateProgressFormCaption(String caption)` -- Update progress caption
- `Void UpdateProgressFormDescription(String description)` -- Update progress description
- `Void UpdateProgressFormValue(Int32 value)` -- Update progress value
- `Void UpdateProgressFormValue(Int32 value, String description)` -- Update progress value with text
- `Void UpdateProgressFormValue(Int32 index, Int32 count)` -- Update progress (index/count)
- `Void UpdateProgressFormValue(Int32 index, Int32 count, String description)` -- Update progress (index/count/text)
- `Void CloseProgressForm()` -- Close progress form
- `Void CloseInternalProgressForm()` -- Close internal progress form
- `Void ShowWaitForm()` -- Show wait form
- `Void ShowWaitForm(String caption, String description)` -- Show wait form with caption
- `Void UpdateWaitForm(String caption, String description)` -- Update wait form
- `Void UpdateWaitFormCaption(String caption)` -- Update wait caption
- `Void UpdateWaitFormDescription(String description)` -- Update wait description
- `Void CloseWaitForm()` -- Close wait form
- `Void CloseInternalWaitForm()` -- Close internal wait form

#### Tooltip
- `ToolTip GetToolTip()` -- Get tooltip control
- `Void ShowTooltip(String text, Point point, Boolean autoHide, Int32 displayTime)` -- Show tooltip
- `Void HideTooltip()` -- Hide tooltip

#### Dialogs
- `Void ShowSettingDialog()` -- Show settings dialog

#### Utility
- `String GetEntryAssemblyFullPath()` -- Get entry assembly full path
- `String GetEntryAssemblyName()` -- Get entry assembly name
- `String GetEntryAssemblyPath()` -- Get entry assembly path
- `Void SetCustomKeyDown(Keys key)` -- Set custom key down
- `Boolean LeftAlign(String text, Int32 width)` -- Left align text

---

## Controls Namespace (`VIZCore3DX.NET.Controls`)

### ViewControl

_(No public constructors, properties, or methods exposed)_

### ModelTreeControl

#### Constructor
- `ModelTreeControl(VIZCore3DXControl ctrl)`

#### Properties
- `IntPtr CompartmentHandle { get/set }`
- `ModelTreeManager ModelTree { get/set }`
- `IntPtr PropertyHandle { get/set }`

#### Methods
- `Void HideModelTreeContextMenu()`

### CoreControl

#### Properties
- `FrameManager Frame { get/set }`
- `LicenseManager License { get/set }`
- `ModelManager Model { get/set }`
- `Object3DManager Object3D { get/set }`
- `ReviewManager Review { get/set }`
- `SectionManager Section { get/set }`
- `SelectionBoxManager SelectionBox { get/set }`
- `SettingManager Setting { get/set }`
- `ViewManager View { get/set }`

### NoteControl

#### Constructor
- `NoteControl(VIZCore3DXControl mainCtrl)`

### MeasureControl

#### Constructor
- `MeasureControl(VIZCore3DXControl mainCtrl)`

### SectionControl

#### Constructors
- `SectionControl()`
- `SectionControl(VIZCore3DXControl mainCtrl)`

### SnapshotControl

#### Constructor
- `SnapshotControl(VIZCore3DXControl mainCtrl)`

### MiniViewControl

#### Constructor
- `MiniViewControl(VIZCore3DXControl ctrl)`

### UDAControl

#### Constructor
- `UDAControl(VIZCore3DXControl mainCtrl)`

#### Methods
- `Void Initialize()`

### StructureBrowserControl

#### Constructor
- `StructureBrowserControl()`

#### Properties
- `String SelectedFilePath { get/set }`
- `String SelectedNodePath { get }`

### UserViewControl

#### Constructor
- `UserViewControl()`

### GeometryPropertyControl

#### Constructor
- `GeometryPropertyControl()`

#### Methods
- `Void CopyToClipboard()`

---

## ViewManager (`VIZCore3DX.NET.Manager.ViewManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Boolean EnableBoxSelectionFrontObjectOnly { get/set }`
- `Boolean EnvironmentLight { get/set }`
- `MouseBasedObjectMoveManager MouseBasedObjectMove { get/set }`
- `Boolean PhongShading { get/set }`
- `PlasticManager Plastic { get/set }`
- `Projections Projection { get/set }`
- `Boolean RealtimeShadow { get/set }`
- `Single RotationAngle { get/set }`
- `Axis RotationAxis { get/set }`
- `Color SelectionColor { get/set }`
- `Boolean SilhouetteEdge { get/set }`
- `Boolean Ssao { get/set }`
- `XRayManager XRay { get/set }`

### Events
- `ViewDefaultMouseDoubleClickEventHandler OnViewDefaultMouseDoubleClickEvent`
- `ViewDefaultMouseDownEventHandler OnViewDefaultMouseDownEvent`
- `ViewDefaultMouseMoveEventHandler OnViewDefaultMouseMoveEvent`
- `ViewDefaultMouseUpEventHandler OnViewDefaultMouseUpEvent`
- `ViewDefaultMouseWheelEventHandler OnViewDefaultMouseWheelEvent`
- `ViewDragDropEventHandler OnViewDragDrop`
- `ViewDragDropEventHandler OnViewDragEnter`
- `ViewDragLeaveEventHandler OnViewDragLeave`
- `ViewDragDropEventHandler OnViewDragOver`

### Methods
- `Image CaptureImage(Point start, Point end)`
- `Image CaptureImage(Rectangle rectangle)`
- `Image CaptureImage(Int32 x, Int32 y, Int32 width, Int32 height)`
- `Image CaptureImage()`
- `Void CaptureImageToClipboard()`
- `Void CaptureImageToClipboard(Point start, Point end)`
- `Void CaptureImageToClipboard(Rectangle rectangle)`
- `Void CaptureImageToClipboard(Int32 x, Int32 y, Int32 width, Int32 height)`
- `Single DegreesToRadians(Single degree)`
- `Void FitToView()`
- `Void FitToView(Vertex3D pivot)`
- `Void FlyToObject3d(List<Object3DEntry> entrys, Single zoomRatio)`
- `Void FlyToObject3d(Single zoomRatio)`
- `Void FlyToObject3d(List<Node> nodes, Single zoomRatio)`
- `ContextMenuStrip GetContextMenu(ViewContextMenuKind kind)`
- `Int32 GetSubViewCount()`
- `Void MoveCamera(Single x, Single y, Single z)`
- `Void MoveCamera(CameraDirection camera)`
- `Void MoveCamera(Vertex3D point)`
- `Void MoveCenterToObject3d()`
- `Single RadiansToDegrees(Single radian)`
- `Void ResetView()`
- `Vertex3D ScreenToWorld(Single x, Single y, Single z)`
- `Vertex3D ScreenToWorld(Vertex3D screen)`
- `Void SelectActiveView(Int32 id)`
- `Void SetContextMenu(ViewContextMenuKind kind, ContextMenuStrip contextMenu)`
- `Void SetDefaultView(BoundBox3D box)`
- `Void SetSubVeiw(Int32 count)`
- `Vertex3D WorldToScreen(Single x, Single y, Single z)`
- `Vertex3D WorldToScreen(Vertex3D world)`

---

## ModelManager (`VIZCore3DX.NET.Manager.ModelManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `String AddFilter { get }`
- `Boolean AllowDuplicateModel { get/set }`
- `BoundBox3D BoundBox { get }`
- `Int32 Count { get }`
- `Boolean EnableBody { get/set }`
- `String ExportFilter { get }`
- `List<String> Files { get }`
- `Boolean GenerateEdgeData { get/set }`
- `String OpenFilter { get }`
- `String SaveFilter { get }`
- `String SaveFilterVIZX { get }`

### Events
- `ModelClosedEventHandler OnModelClosedEvent`
- `ModelOpendEventHandler OnModelOpenedEvent`
- `ModelProgressChangedEventHandler OnModelProgressChangedEvent`

### Methods
- `Boolean Add(String[] files, Boolean updateData)`
- `Boolean Add(List<String> files)`
- `Boolean Add(List<String> files, Boolean updateData)`
- `Boolean Add(String[] files)`
- `Boolean AddFileDialog()`
- `Boolean Append(String[] files)`
- `Boolean Append(String[] files, Dictionary<Int32, List<Node>>& appendedNodes, Boolean updateData)`
- `Boolean Append(List<String> files)`
- `Boolean Append(List<String> files, Boolean updateData)`
- `Boolean Append(String[] files, Boolean updateData)`
- `Boolean AppendFileDialog()`
- `Void Close()`
- `Boolean Contains(String name, CompareOption option)`
- `Boolean ExportFileDialog(Boolean showFileInExplorer)`
- `Boolean ExportIdtf(String file, ModelExportFilter filter)`
- `Boolean ExportIdtf(String file)`
- `Void ExportModelDialog()`
- `Void ExportStructure(String path, Boolean structure, Boolean part, Boolean body, Boolean openExplorer)`
- `Void ExportStructureDialog()`
- `Boolean ExportVIZ(String file, ModelExportFilter filter)`
- `Boolean ExportVIZX(String file)`
- `Boolean IsOpen(String file)`
- `Boolean IsOpen()`
- `Boolean IsOpenByName(String name, CompareOption option)`
- `Void LoadNodeDefaultProperties()`
- `Boolean Open(String file)`
- `Boolean OpenFileDialog()`
- `Boolean SaveAsFileDialog()`
- `Boolean SaveAsVIZX(String file)`
- `Boolean SaveFileDialog()`
- `Boolean SaveVIZX(String file)`

---

## Object3DManager (`VIZCore3DX.NET.Manager.Object3DManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `ColorManager Color { get/set }`
- `FindManager Find { get/set }`
- `LockedSelectManager LockedSelect { get/set }`
- `TransformManager Transform { get/set }`
- `UDAManager UDA { get/set }`

### Events
- `NodeChangedEventHandler OnNodeEvent`
- `Object3DRemovedNodeEventHandler OnObject3DRemoved`
- `Object3DSelectedEventHandler OnObject3DSelected`
- `Object3DVisibleChangedEventHandler OnObject3DVisibleChangedEvent`

### Methods
- `Void CopyNodeNameToClipboard()`
- `Void Delete(List<Node> nodes)`
- `Void DeleteSelectedObject3D(Boolean alert)`
- `List<Node> FromBox(BoundBox3D box, BoxRelation relation, Boolean isBodyOnly)`
- `List<Node> FromDepth(Int32 depth)`
- `Node FromEntry(Int32 entityID, Int32 index)`
- `List<Node> FromFilter(Object3dFilter filter)`
- `Node FromScreen(Int32 x, Int32 y)`
- `List<Node> FromZone(BoundBox3D boundBox, BoundBoxSearchOption option, Boolean visibleOnly)`
- `List<Node> FromZone(Single minX, Single minY, Single minZ, Single maxX, Single maxY, Single maxZ, BoundBoxSearchOption option, Boolean visibleOnly)`
- `List<Node> FromZone(Vertex3D min, Vertex3D max, BoundBoxSearchOption option, Boolean visibleOnly)`
- `Int32 GetBodyCount(Int32 entityID, Int32 index)`
- `BoundBox3D GetBoundBox(List<Node> nodes, Boolean visibleOnly)`
- `BoundBox3D GetBoundBox(List<Node> nodes)`
- `Vertex3D GetCenter(List<Node> nodes, Boolean visibleOnly)`
- `List<Node> GetChildObject3d(Node node, Object3DChildOption option)`
- `List<Node> GetChildObject3d(Int32 entityID, Int32 index, NodeFilterKind filter)`
- `Int32 GetNodeCount()`
- `List<Node> GetNodeFromDepthAmongParts(Int32 depth, List<Node> nodes)`
- `NodeKind GetNodeKind(Int32 entityID, Int32 index)`
- `Dictionary<Node, String> GetNodeNameMap()`
- `Dictionary<Node, String> GetNodeNameMap(Object3dFilter filter)`
- `Dictionary<Node, String> GetNodeNameMapFromDepth(Int32 depth)`
- `String GetNodePath(Int32 entityID, Int32 index)`
- `Dictionary<Node, String> GetNodePathMap()`
- `List<Node> GetNodes(String name)`
- `Node GetNodes(Int32 entityId, Int32 index)`
- `List<Node> GetNodes(List<Object3DEntry> entrys)`
- `Dictionary<Node, List<Node>> GetNodes(String name, Boolean fullMatch, Boolean assemblyOnly)`
- `Node GetObjectByScreenPosition(Int32 x, Int32 y)`
- `Node GetParentNode(Node node)`
- `List<Node> GetRootNodes()`
- `Boolean GetSelectedObjectVisibleStatus()`
- `Boolean HasSelectedObjects()`
- `Node HitTest(Int32 x, Int32 y)`
- `Boolean IsChildObject3d(Int32 entityID, Int32 parentIndex, Int32 nodeIndex)`
- `Void RemoveNodeWithoutBody()`
- `Void Select(Node node, Boolean selection, Boolean pivot)`
- `Void Select(Object3dSelectionModes mode)`
- `Void Select(List<Node> nodes, Boolean selection, Boolean pivot)`
- `Void SelectByBox(Object3DSelectionBoxModes mode)`
- `Node SelectByScreenPosition(Int32 x, Int32 y, Boolean append)`
- `Void Show(Node node, Boolean visible)`
- `Void Show(List<Node> nodes, Boolean visible)`
- `Void Show(Object3DKind kind, Boolean visible)`
- `Void Show(String keyword, Boolean visible, Boolean fullMatch)`
- `Void ShowSearchForSpaceDialog()`

---

## MeasureManager (`VIZCore3DX.NET.Manager.MeasureManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `List<MeasureItem> Items { get }`
- `Color MeasureArrowColor { get/set }`
- `Color MeasureBoxColor { get/set }`
- `Color MeasureBoxStrokeColor { get/set }`
- `Color MeasureLineColor { get/set }`
- `Color MeasureTextColor { get/set }`
- `Boolean Visible { set }`

### Events
- `MeasureEventHandler OnAddMeasureEvent`

### Methods
- `Void AddBasicAngle()`
- `Void AddBasicDistance()`
- `Void AddBasicPosition()`
- `Void Clear()`
- `Void Delete(Int32 id)`
- `Void Delete(List<MeasureItem> items)`
- `Void Delete()`
- `Void Delete(List<Int32> ids)`
- `Boolean ExportJson(String path)`
- `Int32 GetCount()`
- `MeasureItem GetItem(Int32 id)`
- `Int32 GetSelectedCount()`
- `List<MeasureItem> GetSelectedItems()`
- `List<MeasureItem> GetVisibleItems()`
- `Void Select(Boolean selection)`
- `Void Select(Int32 id, Boolean selection)`
- `Void Select(List<Int32> ids, Boolean selection)`
- `Void Select(List<MeasureItem> items, Boolean selection)`
- `Void Show(Boolean visible)`
- `Void Show(Int32 id, Boolean visible)`
- `Void Show(List<Int32> ids, Boolean visible)`
- `Void Show(List<MeasureItem> items, Boolean visible)`

---

## NoteManager (`VIZCore3DX.NET.Manager.NoteManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Color ArrowColor { get/set }`
- `Color BackgroundColor { get/set }`
- `Color FontColor { get/set }`
- `List<NoteItem> Items { get }`
- `Color LineColor { get/set }`
- `Color NoteArrowColor { get/set }`
- `Color NoteBoxColor { get/set }`
- `Color NoteBoxStrokeColor { get/set }`
- `Color NoteLineColor { get/set }`
- `Color NoteTextColor { get/set }`
- `Boolean Visible { set }`

### Methods
- `Int32 AddNote2D(String text, PointF position)`
- `Void AddNote2D(String text)`
- `Int32 AddNote2D(String text, Single x, Single y)`
- `Void AddNote2DDialog()`
- `Int32 AddNote3D(String text, Single x, Single y, Single z)`
- `Int32 AddNote3D(String text, Vector3D position)`
- `Void AddNote3D(String text)`
- `Int32 AddNote3D(String text, Vertex3D position)`
- `Void AddNote3DDialog()`
- `Int32 AddNoteSurface(String text, Single x, Single y, Single z, Single surfaceX, Single surfaceY, Single surfaceZ)`
- `Void AddNoteSurface(String text)`
- `Int32 AddNoteSurface(String text, Vertex3D position, Vertex3D surface)`
- `Void AddNoteSurfaceDialog()`
- `Void Clear()`
- `Boolean CopySelectedItemTitle()`
- `Void Delete(Int32 id)`
- `Void Delete(List<Int32> ids)`
- `Void Delete(List<NoteItem> items)`
- `Void Delete()`
- `Void Delete(NoteKind kind)`
- `Boolean EditNoteText(Int32 noteId, String text)`
- `Boolean EditNoteTextDialog(NoteItem item)`
- `List<Int32> GetID()`
- `NoteItem GetItem(Int32 id)`
- `List<NoteItem> GetList()`
- `List<NoteItem> GetNoteItems()`
- `List<NoteItem> GetSelectedItems()`
- `List<NoteItem> GetVisibleItems()`
- `Void Select(Int32 id, Boolean selection)`
- `Void Show(List<NoteItem> note, Boolean visible)`
- `Void Show(List<Int32> ids, Boolean visible)`
- `Void Show(Boolean visible)`
- `Void ShowByKind(Boolean surfaceNote, Boolean threeDNote, Boolean twoDNote, Boolean visible)`

---

## SectionManager (`VIZCore3DX.NET.Manager.SectionManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Color DisabledSectionLineColor { get/set }`
- `Color HighlightedHandleColor { get/set }`
- `Color HighlightedSectionLineColor { get/set }`
- `Color SectionLineColor { get/set }`
- `Single SectionLineThickness { get/set }`
- `Color SectionPlaneColor { get/set }`
- `List<Section> Sections { get }`
- `Color SelectedSectionLineColor { get/set }`
- `Boolean ShowSectionLine { get/set }`
- `Color XHandleColor { get/set }`
- `Color YHandleColor { get/set }`
- `Color ZHandleColor { get/set }`

### Events
- `SectionEventHandler OnSectionEvent`

### Methods
- `Section Add(Boolean partSection, Axis direction)`
- `Section Add(Boolean partSection, Boolean visibleOthers, Axis direction)`
- `Section AddBox(BoundBox3D boundBox)`
- `Section AddBox(Boolean partSection, Single margine)`
- `Section AddInBox(BoundBox3D boundBox)`
- `Section AddInBox()`
- `Void Align(SectionPlaneDirectionType type)`
- `Void Clear()`
- `Void Delete()`
- `Void Delete(Int32 id)`
- `Void Delete(Section section)`
- `Void Delete(List<Int32> ID)`
- `Void Delete(List<Section> list)`
- `Void Deselect()`
- `Void Enable(Section section, Boolean enable)`
- `Void Enable(Int32 id, Boolean enable)`
- `Void Enable(Boolean enable)`
- `Void Enable(List<Section> sections, Boolean enable)`
- `Void Enable(List<Int32> ids, Boolean enable)`
- `Void EnableAll(Boolean enable)`
- `Section FromID(Int32 id)`
- `SectionControl GetSectionControl()`
- `Void Select(Section section)`
- `Void Select(Int32 ID)`
- `Void SetBoxPlaneSize(Int32 id, SectionPlanePositionType type, Single position)`
- `Void SetBoxSize(Int32 id, Vertex3D min, Vertex3D max)`
- `Void SetBoxSize(Int32 id, Vertex3D center)`
- `Void SetBoxSize(Int32 id, BoundBox3D boundBox)`
- `Void Show(List<Int32> ids, Boolean visible)`
- `Void Show(List<Section> sections, Boolean visible)`
- `Void Show(Boolean visible)`
- `Void Show(Int32 id, Boolean visible)`
- `Void Show(Section section, Boolean visible)`
- `List<Section> ShowAll(Boolean visible)`

---

## ReviewManager (`VIZCore3DX.NET.Manager.ReviewManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Single ArrowHeadSize { get/set }`
- `Color HighlightedReviewFillColor { get/set }`
- `Color HighlightedReviewStrokeColor { get/set }`
- `List<ReviewItem> Items { get }`
- `MeasureManager Measure { get/set }`
- `NoteManager Note { get/set }`
- `Color SelectedReviewStrokeColor { get/set }`
- `UserViewManager UserView { get/set }`

### Events
- `ReviewChangedEventHandler OnReviewChangedEvent`
- `EventHandler OnReviewDeleteEvent`
- `EventHandler OnReviewHideEvent`
- `ReviewRelatedEventHandler OnReviewRelatedEvent`

### Methods
- `Void Clear()`
- `Void Delete()`
- `Void Delete(Int32 id)`
- `Void Delete(List<Int32> ids)`
- `Int32 GetCount()`
- `Int32 GetID(Int32 index)`
- `ReviewItem GetItem(Int32 id)`
- `Void Select(Int32 id, Boolean selection)`
- `Void Select(Boolean selection)`
- `Void Select(List<Int32> id, Boolean selection)`
- `Void Show(List<Int32> ids, Boolean visible)`
- `Void Show(Boolean visible)`
- `Void Show(Int32 id, Boolean visible)`
- `Void Show(List<ReviewItem> items, Boolean visible)`
- `Boolean UpdateText(Int32 id, String title)`

---

## SelectionBoxManager (`VIZCore3DX.NET.Manager.SelectionBoxManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Events
- `SelectionBoxClearedEventHandler OnSelectionBoxClearedEvent`
- `SelectionBoxDeletedEventHandler OnSelectionBoxDeletedEvent`
- `SelectionBoxDividedEventHandler OnSelectionBoxDividedEvent`
- `SelectionBoxGroupItemResizedEventHandler OnSelectionBoxGroupItemResizedEvent`
- `SelectionBoxMergedEventHandler OnSelectionBoxMergedEvent`

### Methods
- `Void Clear()`
- `List<SelectionBox> GetGroup()`
- `Color GetTransparencyColor(Color color, Int32 transparency)`
- `Boolean Grouping(List<Int32> id, Axis axis)`
- `Boolean Grouping(List<Int32> id)`
- `Boolean Ungroup()`

---

## FindManager (`VIZCore3DX.NET.Manager.FindManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Methods
- `List<Node> QuickSearch(List<Node> resultData, List<String> keyword, Boolean joinCondition, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)`
- `List<Node> QuickSearch(String name, Boolean fullMatch)`
- `List<Node> QuickSearch(List<String> keyword, Boolean joinCondition, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)`
- `List<Node> QuickSearch(String name, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)`
- `Void ShowQuickSearchDialog()`
- `List<String> UpperKeywords(List<String> keywords)`

---

## TransformManager (`VIZCore3DX.NET.Manager.TransformManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Events
- `HandleDragFinishedEventHandler OnHandleDragFinishedEvent`

### Methods
- `Void Move(List<Node> nodes, Single x, Single y, Single z, Boolean zeroBase)`
- `Void Move(Vertex3D vertex, Boolean zeroBase)`
- `Void MoveDialog()`
- `Void MoveTo(List<Node> nodes, Single x, Single y, Single z, Boolean zeroBase)`
- `Void MoveTo(List<Node> nodes, Vertex3D position)`
- `Void RestoreTransform(List<Node> nodes)`
- `Void RestoreTransform()`
- `Void RestoreTransformAll()`
- `Void Rotate(Single x, Single y, Single z, Boolean zeroBase)`
- `Void RotateDialog()`
- `Void Transform(List<Node> nodes, Matrix3D matrix, Boolean zeroBase)`

---

## LicenseManager (`VIZCore3DX.NET.Manager.LicenseManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `DateTime AuthenticationTime { get }`
- `LicenseMethods LicenseMethod { get }`
- `Products Product { get }`

### Methods
- `LisenceServerCurrentStatus GetLicenseServerCurrentStatus()`
- `List<Products> GetLicenseServerProducts()`
- `Boolean IsAuthentication()`
- `LicenseResults LicenseFile(String path)`
- `LicenseResults LicenseFile(String path, Products product)`
- `LicenseResults LicenseServer(String ip, Int32 port, Products product)`
- `LicenseResults LicenseServer(String ip, Int32 port)`
- `LicenseResults ReconnectServer()`

---

## SettingManager (`VIZCore3DX.NET.Manager.SettingManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Methods
- `Boolean Export()`
- `Boolean Export(String path)`
- `Boolean ExportDialog()`
- `Boolean Load(String path)`
- `Boolean Load()`
- `Boolean LoadDialog()`

---

## ModelTreeManager (`VIZCore3DX.NET.Manager.ModelTreeManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `IntPtr Handler { get }`

### Events
- `ModelTreeMouseDownEventHandler OnModelTreeMouseDownEvent`
- `ModelTreeMouseUpEventHandler OnModelTreeMouseUpEvent`

### Methods
- `Void Collapse(Node node)`
- `Void Expand(Node node)`
- `ContextMenuStrip GetContextMenu(ModelTreeContextMenuKind kind)`
- `Void SetContextMenu(ModelTreeContextMenuKind kind, ContextMenuStrip contextMenu)`

---

## ColorManager (`VIZCore3DX.NET.Manager.ColorManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Events
- `ColorChangedEventHandler OnColorChangedEvent`

### Methods
- `Boolean ChangeAlphaDialog()`
- `Boolean ChangeColorDialog()`
- `Boolean ChangeTransparencyDialog()`
- `Dictionary<Node, Single> GetAlpha(List<Object3DEntry> entrys)`
- `Single GetAlpha()`
- `Color GetColor(Node node)`
- `Color GetColor()`
- `Dictionary<Node, Single> GetTransparency(List<Object3DEntry> entrys)`
- `Single GetTransparency()`
- `Color GetTransparencyColor(Color color, Int32 transparency)`
- `Void Restore()`
- `Void RestoreAll()`
- `Void RestoreAlpha()`
- `Void RestoreAlpha(List<Node> node)`
- `Void RestoreAlphaAll()`
- `Void RestoreColor(List<Node> nodes)`
- `Void RestoreColor()`
- `Void RestoreColorAll()`
- `Void RestoreTransparency(List<Node> node)`
- `Void RestoreTransparency()`
- `Void RestoreTransparencyAll()`
- `Void SetAlpha(List<Node> nodes, Int32 alpha)`
- `Void SetAlpha(Int32 alpha)`
- `Void SetColor(List<Node> nodes, Color color)`
- `Void SetColor(Color color)`
- `Void SetColorAndAlpha(List<Node> nodes, Color color, Int32 alpha)`
- `Void SetColorAndTransparency(List<Node> nodes, Color color, Int32 transparency)`
- `Void SetTransparency(Int32 transparency)`
- `Void SetTransparency(List<Node> nodes, Int32 transparency)`
- `Void SetVisibleObjectsAlpha(Int32 alpha)`
- `Void SetVisibleObjectsColor(Color color)`
- `Void SetVisibleObjectsColorAndAlpha(Color color, Int32 alpha)`
- `Void SetVisibleObjectsColorAndTransparency(Color color, Int32 transparency)`
- `Void SetVisibleObjectsTransparency(Int32 transparency)`

---

## FrameManager (`VIZCore3DX.NET.Manager.FrameManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `String Filter { get/set }`
- `BoundBox3D GridArea { get/set }`
- `GridAreaMode GridAreaMode { get/set }`
- `Boolean HasFrame { get }`
- `Single Margin { get/set }`
- `GridMarginType MarginType { get/set }`
- `Boolean Visible { get/set }`
- `Boolean XYPlane { get/set }`
- `Boolean YZPlane { get/set }`
- `Boolean ZXPlane { get/set }`

### Methods
- `Void Clear()`
- `List<FrameItem> GetGridItems(Axis axis)`
- `FramePosition GetPosition(Axis axis, String keyword)`
- `FrameItem GetSnap(Axis axis, Int32 point)`
- `String GetSnapString(Axis axis, Int32 point)`
- `Boolean Open(String file)`
- `Boolean OpenFileDialog()`
- `Void ReDraw()`

---

## UDAManager (`VIZCore3DX.NET.Manager.UDAManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `List<String> Keys { get }`

### Methods
- `Dictionary<String, String> FromEntry(Int32 entityId, Int32 index, Boolean bottomUp)`
- `Dictionary<String, String> FromNode(Node node, Boolean bottomUp)`
- `List<Node> GetNodes(String key, String val)`
- `List<Node> GetNodes(String key, String val, Boolean valueFullMatch)`
- `List<Node> GetNodes(String key, String val, List<Node> nodes, Boolean valueFullMatch)`
- `List<String> GetValues(String key)`
- `Boolean HasKey(Int32 entityId, Int32 index, String key)`
- `Void ShowUDADialog()`
- `Void UpdateKey(Int32 index, String oldKey, String newKey, Boolean recursive)`

---

## UserViewManager (`VIZCore3DX.NET.Manager.UserViewManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Methods
- `Int32 Add(String title)`
- `Void Clear()`
- `Boolean ExportJson(String path)`
- `ReviewItem GetItem(Int32 id)`
- `List<ReviewItem> GetList()`
- `UserViewControl GetUserViewControl()`
- `Image GetUserViewImage(Int32 id)`
- `Void Select(Int32 id)`
- `Void ShowUserViewDialog()`

---

## XRayManager (`VIZCore3DX.NET.Manager.XRayManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `XRayColorTypes ColorType { get/set }`
- `Boolean Enable { get/set }`
- `SelectionObject3DTypes SelectionObject3DType { get/set }`

### Methods
- `Void Clear()`
- `List<Node> GetSelectedNode()`
- `Void Select(List<Node> nodes, Boolean selection, Boolean pivot)`

---

## PlasticManager (`VIZCore3DX.NET.Manager.PlasticManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `PlasticColorTypes ColorType { get/set }`
- `Boolean Enable { get/set }`
- `SelectionObject3DTypes SelectionObject3DType { get/set }`

### Methods
- `Void Clear()`
- `List<Node> GetSelectedNode()`
- `Void Select(List<Node> nodes, Boolean selection, Boolean pivot)`

---

## MouseBasedObjectMoveManager (`VIZCore3DX.NET.Manager.MouseBasedObjectMoveManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Methods
- `Void DeleteLinkedReview(Int32 groupId)`
- `Void DeleteLinkedReview(Int32 groupId, Int32 reviewId)`
- `List<Node> GetGroupNode(Int32 groupId)`
- `List<ReviewItem> GetLinkedReview(Int32 groupId)`
- `Void LinkReview(Int32 groupId, Int32 reviewId)`

---

## LockedSelectManager (`VIZCore3DX.NET.Manager.LockedSelectManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Events
- `EventHandler OnObject3DLockedSelectChangedEvent`

### Methods
- `Void Add(List<Node> nodes)`
- `Void Add(List<Object3DEntry> entrys)`
- `Void Add()`
- `Void Clear()`
- `Void Delete(List<Object3DEntry> entrys)`
- `Void Delete(List<Node> nodes)`
- `Boolean isLockedSelect(Int32 entityID, Int32 index)`
- `List<Node> List()`

---

## Event Namespace (`VIZCore3DX.NET.Event`)

### EventManager

#### Constructor
- `EventManager()`

---

## Interop Namespace (`VIZCore3DX.NET.Interop`)

### VIZCoreBase

Base class for all Manager and Data classes.

#### Constructors
- `VIZCoreBase()`
- `VIZCoreBase(Core vizcore)`

#### Methods
- `static String CreateRegex(List<String> patterns, Boolean fullmatch, Boolean condition)`

---

## Data Classes (`VIZCore3DX.NET.Data`)

### Node

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructors
- `Node(Int32 entityID, Int32 index)`
- `Node()`

#### Properties
- `Int32 ChildCount { get }`
- `Int32 Depth { get }`
- `Int32 EntityID { get }`
- `Int32 Index { get }`
- `NodeKind Kind { get }`
- `Matrix3D Matrix { get }`
- `String NodeName { get }`
- `String NodePath { get }`
- `Int32 ParentIndex { get }`
- `Boolean Selected { get }`
- `Boolean Visible { get }`

#### Methods
- `Void CopyNodeNameToClipboard()`
- `Void FillData(VIZCore3DXControl vizctrl)`
- `Void FillData()`
- `BoundBox3D GetBoundBox()`
- `Vertex3D GetCenter()`
- `List<Node> GetChildObject3d(Object3DChildOption option)`
- `Node GetParent()`
- `String GetParentName()`
- `List<Node> GetStructure()`
- `Dictionary<String, String> GetUDA()`
- `String GetValidFileName(String replaceChar)`
- `Void Move(Single x, Single y, Single z, Boolean zeroBase)`
- `Void Move(Vector3D distance, Boolean zeroBase)`
- `Void MoveTo(Vector3D v)`
- `Void MoveTo(Single x, Single y, Single z)`
- `Void ResetColor()`
- `Void ResetTransform()`
- `Void ResetTransparency()`
- `Void Rotate(Single x, Single y, Single z, Boolean zeroBase)`
- `Void SetColor(Color color)`
- `Void SetTransparency(Int32 transparency)`
- `String[] SplitNodeName(String separator)`
- `Void Transform(Matrix3D matrix, Boolean zeroBase)`
- `Void TrasformByRawMatrix(Matrix3D matrix)`

---

### CameraData

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `CameraData()`

#### Properties
- `Vertex3D CameraDirection { get/set }`
- `Vertex3D EyePosition { get/set }`
- `BoundBox3D ModelBoundBox { get/set }`
- `Vertex3D ModelCenter { get/set }`
- `Vertex3D RotatePivot { get/set }`
- `Vertex3D UpDirection { get/set }`
- `Single Zoom { get/set }`

#### Methods
- `Void ConvertToMobile()`
- `Void ConvertToVIZZARD()`

---

### BoundBox3D

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructors
- `BoundBox3D()`
- `BoundBox3D(Vertex3D min, Vertex3D max)`
- `BoundBox3D(Vector3D min, Vector3D max)`
- `BoundBox3D(Single x1, Single y1, Single z1, Single x2, Single y2, Single z2)`
- `BoundBox3D(String x1, String y1, String z1, String x2, String y2, String z2)`
- `BoundBox3D(Single[] min, Single[] max)`
- `BoundBox3D(String minmax)`
- `BoundBox3D(Vertex3D center, Single xLength, Single yLength, Single zLength)`

#### Properties
- `Single CenterX { get }`
- `Single CenterY { get }`
- `Single CenterZ { get }`
- `Single Distance { get }`
- `Single LengthX { get }`
- `Single LengthY { get }`
- `Single LengthZ { get }`
- `Single MaxLength { get }`
- `Single MaxLengthXY { get }`
- `Single MaxX { get/set }`
- `Single MaxY { get/set }`
- `Single MaxZ { get/set }`
- `Single MinX { get/set }`
- `Single MinY { get/set }`
- `Single MinZ { get/set }`
- `Boolean ResetData { get }`

#### Methods
- `Void AddBox(BoundBox3D box)`
- `Boolean Contains(Vertex3D v, Boolean xAxis, Boolean yAxis, Boolean zAxis)`
- `Boolean Contains(Vertex3D v)`
- `Boolean Equals(BoundBox3D boundbox, Boolean precision_calculation)`
- `Vertex3D GetCenter()`
- `Single[] GetVertexArrayMax()`
- `Single[] GetVertexArrayMin()`
- `Vertex3D GetVertexMax()`
- `Vertex3D GetVertexMin()`
- `Boolean IsRangeCollide(BoundBox3D box, Single range)`
- `Boolean IsReasonable()`
- `Boolean IsValid(Boolean setZero)`
- `Boolean IsValid()`
- `Void Set(BoundBox3D box)`
- `Void Set(Single x, Single y, Single z)`
- `Void Set(Vertex3D center, Single xLength, Single yLength, Single zLength)`
- `Void Set(Single[] v)`
- `Void Set(Single[] min, Single[] max)`
- `BoundBox3D[] Subtract(BoundBox3D box)`
- `Single[] ToArray()`
- `List<Single> ToList()`
- `String ToString()`
- `String ToStringLength()`
- `String ToStringMax()`
- `String ToStringMin()`

---

### Vector3D

#### Constructors
- `Vector3D()`
- `Vector3D(Single x, Single y, Single z)`
- `Vector3D(String x, String y, String z)`
- `Vector3D(Int32 x, Int32 y, Int32 z)`
- `Vector3D(Double x, Double y, Double z)`
- `Vector3D(Vertex3D v)`
- `Vector3D(Vector3D v)`
- `Vector3D(Single[] v)`
- `Vector3D(Vector3 vector)`

#### Properties
- `Single X { get/set }`
- `Single Y { get/set }`
- `Single Z { get/set }`

#### Methods
- `Vector3D AddValue(Axis axis, Single vals)`
- `Double AngleTo(Vector3D vector)`
- `Boolean BuildAxis(Vector3D& vector1, Vector3D& vector2, Vector3D& vector3)`
- `Vector3D Clone()`
- `Vector3D Cross(Vector3D vector)`
- `static Vector3D Cross(Vector3D vector1, Vector3D vector2)`
- `Single Distance(Vector3D vector)`
- `Single Dot(Vector3D vector)`
- `static Single Dot(Vector3D vector1, Vector3D vector2)`
- `Boolean Equal(Vector3D vector)`
- `static Boolean Equal(Vector3D vector1, Vector3D vector2)`
- `static Vector3D FromVertex3D(Vertex3D v)`
- `Single GetAngleBetweenVectorInDegree(Vector3D vector)`
- `static Vector3D GetDirectionVector(Vertex3D vertexA, Vertex3D vertexB)`
- `Vector3D GetNormalized()`
- `static Single[] GetVectorFloatArray(List<Vector3D> items)`
- `static List<Vertex3D> GetVertexList(String vertex)`
- `Boolean IsZero()`
- `Single Length()`
- `Single Magnitude()`
- `static Vector3D Max(Vector3D vector1, Vector3D vector2)`
- `Void Max(Vector3D vector)`
- `Void Min(Vector3D vector)`
- `static Vector3D Min(Vector3D vector1, Vector3D vector2)`
- `Void Normalize()`
- `Vector3D PointToPoint(Vector3D vector, Single length)`
- `Vector3D PointToVector(Vector3D vector, Single length)`
- `Void Set(Int32 x, Int32 y, Int32 z)`
- `Void Set(Single x, Single y, Single z)`
- `Void SetZero()`
- `Byte[] ToBiniry()`
- `String ToString()`
- `Vertex3D ToVertex3D()`
- `Double XToDouble()`
- `Int32 XToInt32()`
- `Double YToDouble()`
- `Int32 YToInt32()`
- `Double ZToDouble()`
- `Int32 ZToInt32()`

---

### SelectionBox

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Properties
- `BoundBox3D BoundBox { get }`
- `Color FaceColor { get/set }`
- `Color FontColor { get/set }`
- `SelectionBoxFontSize FontSize { get/set }`
- `Int32 GroupId { get }`
- `Int32 ID { get }`
- `String Label { get/set }`
- `Color LineColor { get/set }`
- `Vertex3D MaxPoint { get }`
- `Vertex3D MinPoint { get }`
- `Boolean Show { get }`
- `String Title { get }`

#### Methods
- `Boolean ExportVIZ(String path, Boolean keepStructure)`

---

### SelectionBoxController

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Properties
- `Boolean XAxis { get }`
- `Boolean YAxis { get }`
- `Boolean ZAxis { get }`

---

### Section

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `Section()`

#### Properties
- `BoundBox3D BoundBox { get }`
- `Int32 ID { get }`
- `Boolean IsEnabled { get }`
- `Boolean IsSelected { get }`
- `Boolean IsShown { get }`
- `Boolean IsValid { get }`
- `SectionPlaneDirectionType PlaneDirection { get }`
- `List<SectionPlane> Planes { get }`
- `SectionTypes SectionType { get }`
- `String Title { get }`
- `Boolean Visible { get }`

#### Methods
- `Void Enable(Boolean enable)`
- `Void Select(Boolean enable)`
- `Void Show(Boolean visible)`

---

### SectionPlane

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `SectionPlane()`

#### Properties
- `Vertex3D Center { get }`
- `ClippingTypes Clipping { get }`
- `Int32 EdgeCount { get }`
- `Int32 ID { get }`
- `Boolean IsValid { get }`
- `Vector3D Normal { get }`
- `Vector3D Position { get }`
- `SectionPlanePositionType PositionType { get }`
- `Int32 SectionID { get }`
- `Boolean Selected { get }`
- `String Title { get }`
- `Boolean Visible { get }`

---

### NoteItem

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Properties
- `String Description { get }`
- `Int32 ID { get }`
- `NoteKind Kind { get }`
- `List<NoteItem> OverlappingItems { get/set }`
- `SizeF ScreenDisplaySize { get }`
- `PointF ScreenPosition { get }`
- `Boolean Selected { get }`
- `Object Tag { get/set }`
- `String Title { get }`
- `Boolean Visible { get }`

#### Methods
- `Void UpdateText(String title)`

---

### MeasureItem

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Properties
- `String Description { get }`
- `Int32 ID { get }`
- `ReviewKind Kind { get }`
- `List<Vertex3D> Position { get }`
- `Boolean Selected { get }`
- `MeasureStyle Style { get }`
- `String Title { get }`
- `Boolean Visible { get }`

#### Methods
- `Void UpdatePosition(ReviewPosition reviewPosition, Vertex3D vertex)`
- `Void UpdateText(String title)`

---

### ReviewItem

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `ReviewItem()`

#### Properties
- `String Description { get }`
- `Int32 ID { get }`
- `ReviewKind Kind { get }`
- `Int32 ParentID { get }`
- `Boolean Selected { get }`
- `String Title { get }`
- `Boolean Visible { get }`

#### Methods
- `Image GetSnapshotImage()`

---

### Object3DProperty

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `Object3DProperty()`

#### Properties
- `String AssemblyPath { get }`
- `Vertex3D CenterPoint { get }`
- `String Density { get }`
- `String Mass { get }`
- `Vertex3D MassCenterPoint { get }`
- `Vertex3D MaxPoint { get }`
- `Vertex3D MinPoint { get }`
- `String PartName { get }`
- `SizeToAxis SizeAxis { get }`
- `String SurfaceArea { get }`
- `String SurfaceAreaRawData { get }`
- `String Volume { get }`
- `String VolumeRawData { get }`
- `String Weight { get }`

#### Methods
- `BoundBox3D GetBoundBox()`
- `Void SetDensity(Single density)`

---

### Objects3DProperty

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `Objects3DProperty()`

#### Properties
- `Vertex3D CenterPoint { get }`
- `String Density { get }`
- `String Mass { get }`
- `Vertex3D MassCenterPoint { get }`
- `Vertex3D MaxPoint { get }`
- `Vertex3D MinPoint { get }`
- `SizeToAxis SizeAxis { get }`
- `String SurfaceArea { get }`
- `String SurfaceAreaRawData { get }`
- `String Volume { get }`
- `String VolumeRawData { get }`
- `String Weight { get }`

#### Methods
- `BoundBox3D GetBoundBox()`
- `Void SetDensity(Single density)`

---

### SettingItems

#### Constructor
- `SettingItems()`

#### Properties
- `Color BackgroundColor1 { get/set }`
- `Color BackgroundColor2 { get/set }`
- `BackgroundModes BackgroundMode { get/set }`
- `Single EdgeThickness { get/set }`
- `Boolean EnableAutoFit { get/set }`
- `Boolean EnableBody { get/set }`
- `Boolean EnableEdge { get/set }`
- `Boolean EnableEnvironmentMap { get/set }`
- `Boolean EnableHardwareAcceleration { get/set }`
- `Boolean EnableInertiaRotate { get/set }`
- `Boolean EnableShadow { get/set }`
- `Boolean EnableSsao { get/set }`
- `Single FOV { get/set }`
- `Boolean IsAutomaticRenderingLimitEnabled { get/set }`
- `Boolean IsDebugInfoEnabled { get/set }`
- `Single LightSourceIntensity { get/set }`
- `Int32 PermanentCacheSize { get/set }`
- `Single RenderingLimitInControl { get/set }`
- `Single RenderingLimitPerStep { get/set }`
- `Boolean SectionShowSectionLine { get/set }`
- `Boolean SectionShowSectionPlane { get/set }`
- `Int32 TemporaryCacheSize { get/set }`
- `Boolean ToolbarAnimation { get/set }`
- `Point ToolbarAnimationLocation { get/set }`
- `String ToolbarAnimationPosition { get/set }`
- `String ToolbarAnimationPrePosition { get/set }`
- `Boolean ToolbarClash { get/set }`
- `Point ToolbarClashLocation { get/set }`
- `String ToolbarClashPosition { get/set }`
- `String ToolbarClashPrePosition { get/set }`
- `Boolean ToolbarHome { get/set }`
- `Point ToolbarHomeLocation { get/set }`
- `String ToolbarHomePosition { get/set }`
- `String ToolbarHomePrePosition { get/set }`
- `Boolean ToolbarMeasure { get/set }`
- `Point ToolbarMeasureLocation { get/set }`
- `String ToolbarMeasurePosition { get/set }`
- `String ToolbarMeasurePrePosition { get/set }`
- `Boolean ToolbarNote { get/set }`
- `Point ToolbarNoteLocation { get/set }`
- `String ToolbarNotePosition { get/set }`
- `String ToolbarNotePrePosition { get/set }`
- `Boolean ToolbarPrimitive { get/set }`
- `Point ToolbarPrimitiveLocation { get/set }`
- `String ToolbarPrimitivePosition { get/set }`
- `String ToolbarPrimitivePrePosition { get/set }`
- `Boolean ToolbarSection { get/set }`
- `Point ToolbarSectionLocation { get/set }`
- `String ToolbarSectionPosition { get/set }`
- `String ToolbarSectionPrePosition { get/set }`
- `Boolean ToolbarSimulation { get/set }`
- `Point ToolbarSimulationLocation { get/set }`
- `String ToolbarSimulationPosition { get/set }`
- `String ToolbarSimulationPrePosition { get/set }`
- `Boolean ToolbarSnapShot { get/set }`
- `Point ToolbarSnapShotLocation { get/set }`
- `String ToolbarSnapShotPosition { get/set }`
- `String ToolbarSnapShotPrePosition { get/set }`

---

### FrameItem

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Constructor
- `FrameItem()`

#### Properties
- `Axis Axis { get }`
- `Int32 GridID { get }`
- `String Label { get }`
- `String LabelStr { get/set }`
- `Single Offset { get }`

#### Methods
- `String ToString()`

---

### ModelInformation

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

#### Properties
- `Int32 AssemblyNodeCount { get/set }`
- `Int32 BodyNodeCount { get/set }`
- `SizeToAxis LengthBBox { get/set }`
- `Int32 LinkNodeCount { get/set }`
- `Int32 LockedNodeCount { get/set }`
- `Vertex3D MaxBBox { get/set }`
- `Int32 MeshCount { get/set }`
- `Vertex3D MinBBox { get/set }`
- `Int32 NodeCount { get/set }`
- `Int32 PartNodeCount { get/set }`
- `Int32 SelectedNodeCount { get/set }`
- `Int32 SelectedTopNodeCount { get/set }`
- `Int32 UnloadNodeCount { get/set }`
- `Int32 XmlNodeCount { get/set }`

---

## Key Enums

### NodeKind (`VIZCore3DX.NET.Data.NodeKind`)
- `UNKNOWN = 0`
- `ASSEMBLY = 1`
- `PART = 2`
- `BODY = 3`
- `BODYSET = 4`

### NodeFilterKind (`VIZCore3DX.NET.Data.NodeFilterKind`)
- `ASSEMBLY = 0`
- `PART = 1`
- `BODY = 2`
- `ALL = 3`

### NodeSelectionType (`VIZCore3DX.NET.Data.NodeSelectionType`)
- `Unselected = 0`
- `DirectSelected = 1`
- `IndirectSelected = 2`
- `FixedSelected = 3`

### Object3DKind (`VIZCore3DX.NET.Data.Object3DKind`)
- `ALL = 0`
- `SELECTED = 1`
- `UNSELECTED = 2`
- `VISIBLE = 3`
- `HIDDEN = 4`

### Object3dFilter (`VIZCore3DX.NET.Data.Object3dFilter`)
- `ROOT = 0`
- `FILE = 1`
- `ALL = 2`
- `PART = 3`
- `SELECTED_TOP = 4`
- `SELECTED_ALL = 5`
- `VISIBLE_PART = 8`
- `HIDDEN_NODE = 9`
- `SELECTED_PART = 10`
- `ASSEMBLY = 13`
- `ALL_INCLUDE_BODY = 14`
- `VISIBLE_BODY = 15`

### Object3dSelectionModes (`VIZCore3DX.NET.Data.Object3dSelectionModes`)
- `SELECT_ALL = 0`
- `DESELECT_ALL = 1`
- `INVERT_SELECTION = 2`

### RenderModes (`VIZCore3DX.NET.Data.RenderModes`)
- `WIRE = 0`
- `FLAT = 1`
- `SMOOTH = 2`
- `EDGE = 3`
- `SMOOTH_EDGE = 4`
- `HIDDEN_LINE_REMOVAL = 5`
- `DASH_LINE = 6`

### Projections (`VIZCore3DX.NET.Data.Projections`)
- `Perspective = 0`
- `Orthographic = 1`

### CameraDirection (`VIZCore3DX.NET.Data.CameraDirection`)
- `ISO_PLUS = 0`
- `ISO_MINUS = 1`
- `X_PLUS = 2`
- `X_MINUS = 3`
- `Y_PLUS = 4`
- `Y_MINUS = 5`
- `Z_PLUS = 6`
- `Z_MINUS = 7`

### NavigationModes (`VIZCore3DX.NET.Data.NavigationModes`)
- `PAN = 0`
- `ROTATE = 1`
- `ORBIT = 2`
- `WALK = 3`
- `FLIGHT = 4`

### MeasureKind (`VIZCore3DX.NET.Data.MeasureKind`)
- `BASIC_POSITION = 0`
- `BASIC_DISTANCE = 1`
- `BASIC_ANGLE = 2`
- `MEASURE = 3`
- `DISTANCE = 4`
- `DISTANCE_POINT_TO_MULTIPOINT = 5`
- `DISTANCE_POINT_TO_POINT_BY_CUSTOM_LINE_AXIS = 6`
- `DISTANCE_PARALLEL_PLANE = 7`
- `DISTANCE_MINIMUM = 8`
- `DISTANCE_BOP = 9`
- `DISTANCE_AXIAL_DIRECTION_XYZ = 10`
- `DISTANCE_AXIAL_DIRECTION_X = 11`
- `DISTANCE_AXIAL_DIRECTION_Y = 12`
- `DISTANCE_AXIAL_DIRECTION_Z = 13`
- `DISTANCE_CONTINUOUS = 14`
- `DISTANCE_CONTINUOUS_AXIAL_DIRECTION_X = 15`
- `DISTANCE_CONTINUOUS_AXIAL_DIRECTION_Y = 16`
- `DISTANCE_CONTINUOUSAXIAL_DIRECTION_Z = 17`
- `AREA = 18`
- `ANGLE = 19`
- `INTERSECTION_OF_LINE_AND_PLANE = 20`
- `CYLINDER_CYLINDER_AXIS_CROSS_POINT = 21`
- `BOUNDBOX = 22`
- `BOUNDBOX_BY_PLANE = 23`
- `SPHERE_CENTER = 24`
- `SPHERE_RADIUS = 25`
- `DISTANCE_COP = 26`
- `CIRCLE_3POINT_RADIUS = 27`
- `CIRCLE_CYLINDER_RADIUS = 28`

### Products (`VIZCore3DX.NET.Data.Products`)
- `AUTO = 0`
- `VIZCORE3DX_NET = 69`
- `VIZZARDX = 70`

### LicenseResults (`VIZCore3DX.NET.Data.LicenseResults`)
- `NONE = 0`
- `SUCCESS = 1`
- `UNDEFINED_HOST_PRODUCT = 2`
- `NETWORK_DOWN = 3`
- `UNAUTHORIZED_PRODUCT = 4`
- `EXPIRATION = 5`
- `THROW_EXCEPTION = 6`
- `INVALID_LICENSE_TYPE = 7`
- `AVAILABLE_QUANTITY_EXCEEDS = 8`
- `WRONG_LICENSECODE = 9`
- `WRONG_PRODUCTCODE = 10`
- `WRONG_FILE = 11`
- `UNAUTHORIZED_HARDWARE = 12`
- `WRONG_SERVER_PORT = 13`
- `WRONG_SERVER_IP = 14`
- `LICENSE_SERVER_FULL = 15`
- `LICENSE_SERVER_DOWN = 16`
- `FILE_NOT_FOUND = 17`
- `UNAUTHORIZED_HOST_PRODUCT = 18`
- `NULL_SERVER_IP = 19`
- `NULL_SERVER_PORT = 20`
- `NULL_LICENSE_CODE = 21`
- `NULL_MACADDRESS = 22`
- `NULL_LICENSE_FILE = 23`
- `WRONG_PC_DATE = 24`

### LicenseMethods (`VIZCore3DX.NET.Data.LicenseMethods`)
- `NONE = 0`
- `FILE = 1`
- `SERVER = 2`
- `CODE = 3`

### ModelProgressModes (`VIZCore3DX.NET.Data.ModelProgressModes`)
- `READ = 0`
- `WRITE = 1`
- `MERGE = 2`

### BackgroundImage (`VIZCore3DX.NET.BackgroundImage`)
- `VIZZARD = 0`
- `HHI = 30`
- `HSHI = 31`
- `CUSTOM = -1`

### MouseControls (`VIZCore3DX.NET.MouseControls`)
- `NONE = 0`
- `Wheel = 1`
- `Down_Left = 2`
- `Down_Right = 4`
- `Down_Middle = 8`
- `Up_Left = 16`
- `Up_Right = 32`
- `Up_Middle = 64`
- `DoubleClick_Left = 128`
- `DoubleClick_Right = 256`
- `DoubleClick_Middle = 512`
- `Move = 1024`

### LanguageKind (`VIZCore3DX.NET.Manager.LanguageKind`)
- `UNKNOWN = 0`
- `KOREAN = 1`
- `ENGLISH = 2`
- `CHINESE = 3`
- `JAPANESE = 4`

---

## Referenced Types (not fully reflected)

The following types are referenced by method signatures and properties but were not individually reflected. They are part of the 373 public types in the assembly:

- `Vertex3D` -- 3D point/vertex struct used throughout the API
- `Matrix3D` -- 3x3 or 4x4 transformation matrix
- `Vector3` -- System.Numerics or internal 3D vector
- `SizeToAxis` -- Axis-aligned size data
- `Axis` -- Axis enumeration (X, Y, Z)
- `Object3DEntry` -- Entity ID + Index pair for node identification
- `Object3DChildOption` -- Options for child node retrieval
- `Object3DSelectionBoxModes` -- Box selection mode enum
- `CompareOption` -- String comparison options for model names
- `ModelExportFilter` -- Export filter settings
- `BoxRelation` -- Spatial relationship between bounding boxes
- `BoundBoxSearchOption` -- Search options for zone queries
- `ViewContextMenuKind` -- View context menu type selector
- `ModelTreeContextMenuKind` -- Model tree context menu type selector
- `SectionTypes` -- Section type enum (Plane, Box)
- `SectionPlaneDirectionType` -- Section plane direction
- `SectionPlanePositionType` -- Section plane position type
- `ClippingTypes` -- Clipping mode for section planes
- `NoteKind` -- Note type (Surface, 3D, 2D)
- `ReviewKind` -- Review item kind
- `ReviewPosition` -- Position identifiers within review items
- `MeasureStyle` -- Measure display style
- `SelectionBoxFontSize` -- Font size for selection box labels
- `GridAreaMode` -- Grid area calculation mode
- `GridMarginType` -- Grid margin type
- `FramePosition` -- Frame position data
- `BackgroundModes` -- Background rendering modes
- `XRayColorTypes` -- X-Ray color type options
- `PlasticColorTypes` -- Plastic rendering color types
- `SelectionObject3DTypes` -- Object selection type for X-Ray/Plastic modes
- `LisenceServerCurrentStatus` -- License server status data
- `InitializedVIZCore3DXEventHandler` -- Event handler for initialization
- `ToolbarItemClickedEventHandler` -- Event handler for toolbar clicks
- `ViewKeyDownEventHandler` -- Event handler for key down
- `ViewKeyUpEventHandler` -- Event handler for key up
- `ViewDefaultMouseDoubleClickEventHandler` -- Event handler for mouse double-click
- `ViewDefaultMouseDownEventHandler` -- Event handler for mouse down
- `ViewDefaultMouseMoveEventHandler` -- Event handler for mouse move
- `ViewDefaultMouseUpEventHandler` -- Event handler for mouse up
- `ViewDefaultMouseWheelEventHandler` -- Event handler for mouse wheel
- `ViewDragDropEventHandler` -- Event handler for drag/drop
- `ViewDragLeaveEventHandler` -- Event handler for drag leave
- `ModelClosedEventHandler` -- Event handler for model closed
- `ModelOpendEventHandler` -- Event handler for model opened
- `ModelProgressChangedEventHandler` -- Event handler for model progress
- `NodeChangedEventHandler` -- Event handler for node changes
- `Object3DRemovedNodeEventHandler` -- Event handler for node removal
- `Object3DSelectedEventHandler` -- Event handler for object selection
- `Object3DVisibleChangedEventHandler` -- Event handler for visibility changes
- `MeasureEventHandler` -- Event handler for measure events
- `SectionEventHandler` -- Event handler for section events
- `ReviewChangedEventHandler` -- Event handler for review changes
- `ReviewRelatedEventHandler` -- Event handler for review related events
- `SelectionBoxClearedEventHandler` -- Event handler for selection box cleared
- `SelectionBoxDeletedEventHandler` -- Event handler for selection box deleted
- `SelectionBoxDividedEventHandler` -- Event handler for selection box divided
- `SelectionBoxGroupItemResizedEventHandler` -- Event handler for selection box group resized
- `SelectionBoxMergedEventHandler` -- Event handler for selection box merged
- `HandleDragFinishedEventHandler` -- Event handler for handle drag finished
- `ColorChangedEventHandler` -- Event handler for color changes
- `ModelTreeMouseDownEventHandler` -- Event handler for model tree mouse down
- `ModelTreeMouseUpEventHandler` -- Event handler for model tree mouse up
