# VIZCore3DXControl (`VIZCore3DX.NET.VIZCore3DXControl`)

Main entry-point UserControl. Place on a WinForms Form to use the 3D viewer.

Base: `System.Windows.Forms.UserControl`

## Constructor

- `VIZCore3DXControl()`

## Manager Properties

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

## UI Properties

- `Image CustomCursorImage { get/set }` — Custom cursor image
- `Boolean EnableProgressForm { get/set }` — Enable built-in progress form
- `Boolean EnableWaitForm { get/set }` — Enable built-in wait form
- `Panel InformationPanel { get }` — Information panel
- `MouseControls MouseControl { get/set }` — Mouse control flags
- `StatusStrip Statusbar { get }` — Status bar control
- `Boolean TabSnapshotEnabled { get/set }` — Tab snapshot enabled
- `ToolStrip ToolbarAnimation { get }` — Animation toolbar
- `ToolStrip ToolbarClash { get }` — Clash toolbar
- `ToolStrip ToolbarMain { get }` — Main toolbar
- `ToolStrip ToolbarMeasure { get }` — Measure toolbar
- `ToolStrip ToolbarNote { get }` — Note toolbar
- `ToolStrip ToolbarPrimitive { get }` — Primitive toolbar
- `ToolStrip ToolbarSection { get }` — Section toolbar
- `ToolStrip ToolbarSimulation { get }` — Simulation toolbar
- `ToolStrip ToolbarSnapshot { get }` — Snapshot toolbar
- `ToolStripContainer ToolStripContainer { get }` — ToolStrip container
- `String VIZCore3DXVersion { get }` — VIZCore3DX version string

## Events

- `InitializedVIZCore3DXEventHandler OnInitializedVIZCore3DX` — Fired after initialization
- `ToolbarItemClickedEventHandler OnToolbarItemClicked` — Toolbar item clicked
- `ViewKeyDownEventHandler OnVIZCore3DXKeyDown` — Key down in view
- `ViewKeyUpEventHandler OnVIZCore3DXKeyUp` — Key up in view

## Methods

### Initialization
- `Void InitializeControl()` — Initialize control

### Rendering
- `Void BeginUpdate()` — Begin batch update (suppress rendering)
- `Void EndUpdate()` — End batch update (resume rendering)
- `Void Update()` — Force update/redraw

### Progress / Wait Forms
- `Void ShowProgressForm()` — Show progress form
- `Void ShowProgressForm(String caption, String description)` — Show progress form with caption
- `Void UpdateProgressForm(String caption, String description, Int32 value)` — Update progress
- `Void UpdateProgressForm(String caption, String description)` — Update progress text
- `Void UpdateProgressFormCaption(String caption)` — Update progress caption
- `Void UpdateProgressFormDescription(String description)` — Update progress description
- `Void UpdateProgressFormValue(Int32 value)` — Update progress value
- `Void UpdateProgressFormValue(Int32 value, String description)` — Update progress value with text
- `Void UpdateProgressFormValue(Int32 index, Int32 count)` — Update progress (index/count)
- `Void UpdateProgressFormValue(Int32 index, Int32 count, String description)` — Update progress (index/count/text)
- `Void CloseProgressForm()` — Close progress form
- `Void CloseInternalProgressForm()` — Close internal progress form
- `Void ShowWaitForm()` — Show wait form
- `Void ShowWaitForm(String caption, String description)` — Show wait form with caption
- `Void UpdateWaitForm(String caption, String description)` — Update wait form
- `Void UpdateWaitFormCaption(String caption)` — Update wait caption
- `Void UpdateWaitFormDescription(String description)` — Update wait description
- `Void CloseWaitForm()` — Close wait form
- `Void CloseInternalWaitForm()` — Close internal wait form

### Tooltip
- `ToolTip GetToolTip()` — Get tooltip control
- `Void ShowTooltip(String text, Point point, Boolean autoHide, Int32 displayTime)` — Show tooltip
- `Void HideTooltip()` — Hide tooltip

### Dialogs
- `Void ShowSettingDialog()` — Show settings dialog

### Utility
- `String GetEntryAssemblyFullPath()` — Get entry assembly full path
- `String GetEntryAssemblyName()` — Get entry assembly name
- `String GetEntryAssemblyPath()` — Get entry assembly path
- `Void SetCustomKeyDown(Keys key)` — Set custom key down
- `Boolean LeftAlign(String text, Int32 width)` — Left align text
