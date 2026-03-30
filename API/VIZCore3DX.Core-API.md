# VIZCore3DX.Core.dll API Reference

DLL 위치: `D:\API\VIZCore3DX.Core.dll`
총 204개 공개 타입, 5개 네임스페이스

## Namespaces

| Namespace | Description |
|---|---|
| `VIZCore3DX` | Core classes (Core, View, Node, Scene, etc.) |
| `VIZCore3DX.Markup` | Markup (Note, Measure, Section, Snapshot, Decal, Sketch) |
| `VIZCore3DX.Settings` | Settings management |
| `VIZCore3DX.License` | License authentication |
| `viz` | Native Core struct |

---

## Core Class (`VIZCore3DX.Core`)

### Constructor
- `Core()`

### Properties (Manager entry points)
- `AnimationManager AnimationManager { get }`
- `CommandManager CommandManager { get }`
- `DecalManager DecalManager { get }`
- `GridManager GridManager { get }`
- `InterferenceChecker InterferenceChecker { get }`
- `Boolean IsFileOpened { get }`
- `AuthenticationResult IsLicenseAuthenticated { get }`
- `LocalizationManager LocalizationManager { get }`
- `MeasureManager MeasureManager { get }`
- `NoteManager NoteManager { get }`
- `Scene Scene { get }`
- `SceneTree SceneTree { get }`
- `SectionManager SectionManager { get }`
- `SelectionManager SelectionManager { get }`
- `SettingsManager SettingsManager { get }`
- `ShapeManager ShapeManager { get }`
- `SketchManager SketchManager { get }`
- `SnapshotManager SnapshotManager { get }`
- `SpaceManager SpaceManager { get }`
- `ViewManager ViewManager { get }`

### Events
- `FileClosed`, `FileOpened`, `FileSaved`, `LicenseServerDisconnected`, `ObjectNullified`

### Methods
- `AuthenticateLicenseByFile(ProductCode, String filePath)`
- `AuthenticateLicenseByServer(ProductCode, String ip, Int32 port)`
- `AuthenticateLicenseByToken(ProductCode, String token)`
- `OpenFile(String filePath) → List<Entity>`
- `OpenFiles(IList<String> filePaths) → List<Entity>`
- `CloseFile()`
- `SaveFile() → Boolean`
- `SaveAsFile(String filePath) → Boolean`
- `ExportMarkup(String filePath, bool notes, bool measures, bool sections, bool snapshots, bool decals, bool grids)`
- `ImportMarkup(String filePath, bool notes, bool measures, bool sections, bool snapshots, bool decals, bool grids)`
- `LockRender()`, `UnlockRender()`, `Render()`, `OnIdle()`, `Dispose()`
- `GetFilePaths() → List<String>`

---

## View Class (`VIZCore3DX.View`)

### Properties
- `Camera Camera { get }`
- `Snapshot ActiveSnapshot { get }`
- `RenderingMode RenderingMode { get/set }` — Shaded(0), Wireframe(1), VisibleWireframe(2)
- `EdgeRenderingMode EdgeRenderingMode { get/set }`
- `MeasureFilter MeasureFilter { get/set }`
- `NoteFilter NoteFilter { get/set }`
- `Single RenderScale { get/set }`
- `Nullable<Color4> OverrideColorAlpha { get/set }`
- Boolean toggles: `IsAxisEnabled`, `IsEdgeEnabled`, `IsEnvironmentMapEnabled`, `IsGridEnabled`, `IsMinimapModeEnabled`, `IsNodeFilterEnabled`, `IsSectionEnabled`, `IsSelectionColorEnabled`, `IsSelectionOutlineEnabled`, `IsShadowEnabled`, `IsSsaoEnabled`, `IsViewCubeEnabled`, `IsViewToolbarEnabled`

### Key Methods
- `Initialize(IntPtr handle)` — attach to WinForms control
- `SetRenderSize(Size size)`
- `Render()`, `LockRender()`, `UnlockRender()`, `StopRender()`
- `CaptureScreenshot(bool shouldCaptureUI) → Image`
- `CaptureScreenshotArray(bool shouldCaptureUI) → byte[]`
- `GetNode(Point) → Node`, `GetNodes(Rectangle, bool) → List<Node>`
- `GetNodeWithPosition(Point) → Tuple<Node, Vector3>`
- **Filter**: `SetNodeFilter(IEnumerable<Node>)`, `ResetNodeFilter()`, `SetSectionFilter(IEnumerable<Section>)`, `ResetSectionFilter()`
- Background: `SetLinearGradientBackgroundColor(...)`, `SetRadialGradientBackgroundColor(...)`
- Mouse/Key forwarding: `OnMouseDown`, `OnMouseUp`, `OnMouseMove`, `OnMouseDoubleClick`, `OnMouseWheel`, `OnKeyDown`

---

## Node Class (`VIZCore3DX.Node` : NullifiableBase)

### Properties
- Identity: `Index`, `EntityID`, `Name { get/set }`, `NodeType`, `Level`, `IsLeaf`
- Hierarchy: `Parent`, `ParentIndex`, `ChildCount`
- Geometry: `BoundingBox`, `RawBoundingBox`, `CenterOfVolume`, `Volume`, `SurfaceArea`, `TriangleCount`, `HasMesh`, `GeometryProperty`
- Aggregate: `AllChildrenCount`, `AllChildrenCenterOfVolume`, `AllChildrenVolume`, `AllChildrenSurfaceArea`, `AllChildrenTriangleCount`, `AllChildrenGeometryProperty`
- Visual: `CustomColor { get/set }`, `CustomAlpha { get/set }`, `CustomColorAlpha { get/set }`, `OriginalColor`, `IsCustomColored`, `IsCustomAlphaEnabled`, `IsOverrideColorIgnored { get/set }`
- State: `IsVisible { get/set }`, `IsSelected { get/set }`, `SelectionState { get/set }`, `SelectionRollupState`
- Transform: `TransformMatrix { get/set }`

### Methods
- `GetChildren() → List<Node>`, `GetAllChildren() → List<Node>`, `GetAttributes() → List<NodeAttribute>`
- `AddAttribute(category, name, value)`, `UpdateAttribute(...)`, `RemoveAttribute(...)`, `RemoveAttributes(...)`
- `Match(QueryCondition) → bool`, `Query(NodeFilter) → QueryResult`, `Query(QueryCondition) → QueryResult`
- `Translate(Vector3)`, `Rotate(Vector3 center, Vector3 rotation)`, `ResetTransformMatrix()`
- `TransformInteractively() → TransformManipulator`
- `GetColorTriangleMesh()`, `GetTransformedColorTriangleMesh()`

---

## Scene Class (`VIZCore3DX.Scene`)

### Properties
- `CompareUtil CompareUtil { get }`
- `String KeyAttributeName { get/set }`

### Events
- `SelectionChanged`, `VisibilityChanged`, `ColorChanged`, `AlphaChanged`, `NameChanged`, `Created`, `Deleted`, `Transformed`, `QueryCompleted`, `QueryProgressChanged`

### Methods
- **Query**: `Query(QueryCondition)`, `Query(NodeFilter)`, `Query(QueryID)`, `Query(entityID, nodeIndex)`, `Query(IEnumerable<QueryID>)`, `Query(IEnumerable<UInt32> idIndexes)`, `Query(EntityFilter)`, `QueryAsync(QueryCondition)`
- `GetEntity(UInt32 entityID) → Entity`
- **Attributes**: `GetNodeAttributeCategories()`, `GetNodeAttributeNames(...)`, `GetNodeAttributeValues(...)`
- **Node Properties**: `LoadNodeDefaultProperties(NodeDefaultPropertyType)`, `UnloadNodeDefaultProperties(...)`, `IsNodeDefaultPropertiesLoaded(...)`
- **Selection**: `SelectNodes(IEnumerable<Node>, bool isSelected, bool isExtended)`, `SetNodesSelectionState(IEnumerable<Node>, NodeSelectionState)`
- `ApplyNodeModifications(IEnumerable<NodeModificationItem>) → List<Node>`

---

## QueryCondition Class

### Properties
- `String NodeName { get/set }` — name pattern
- `Boolean IsNodeNameRegex { get/set }`, `Boolean IsNodeNameCaseSensitive { get/set }`
- `QueryNodeType NodeType { get/set }` — flags: Assembly(1), Part(2), Body(4), BodySet(8), Face(16)
- `Nullable<Boolean> IsVisible { get/set }`
- `Nullable<Boolean> IsLeaf { get/set }`
- `Nullable<Boolean> IsOverrideColorIgnored { get/set }`
- `Nullable<UInt32> NodeLevel { get/set }`
- `Nullable<NodeSelectionState> SelectionState { get/set }`
- `Nullable<BoundingBox3> BoundingBox { get/set }`
- `QueryBoundingBoxRelation BoundingBoxRelation { get/set }` — Disjoint(1), Touch(2), Equal(4), Contain(8), Within(16), Overlap(32)
- `Boolean IsRawBoundingBox { get/set }`
- `List<NodeAttributeQueryCondition> NodeAttributeQueryConditions { get }`
- `NodeAttributeQueryConditionsLogicalOperator NodeAttributeQueryConditionsLogicalOperator { get/set }` — And(0), Or(1)

---

## QueryResult Class (: NullifiableBase)

### Properties
- `IReadOnlyList<Entity> Entities { get }`, `Boolean IsEmpty { get }`, `UInt32 NodeCount { get/set }`

### Methods
- Batch node operations: `SetNodesVisible(bool)`, `SetNodesCustomColor(Color4?)`, `SetNodesCustomAlpha(byte?)`, `SetNodesCustomColorAlpha(Color4?)`, `SelectNodes(bool, bool)`, `SetNodesSelectionState(NodeSelectionState)`, `SetNodesOverrideColorIgnored(bool)`
- Transform: `TranslateNodes(Vector3)`, `RotateNodes(Vector3, Vector3)`, `TransformNodes(Matrix4)`, `ResetNodesTransformMatrix()`, `TransformNodesInteractively()`
- Attributes: `AddNodesAttribute(...)`, `UpdateNodesAttribute(...)`, `RemoveNodesAttribute(...)`, `RemoveNodesAttributes(...)`
- Geometry: `GetNodesBoundingBox()`, `GetNodesRawBoundingBox()`
- `Filter(QueryCondition) → QueryResult`, `DeleteNodes()`

---

## Entity Class (: NullifiableBase)

### Properties
- `UInt32 ID`, `String FilePath`, `Boolean IsEmpty`, `IReadOnlyList<Node> Nodes`, `Matrix4 TransformMatrix { get/set }`

### Methods
- Same batch operations as QueryResult (SetNodesVisible, SetNodesCustomColor, TranslateNodes, etc.)
- `GetNodesBoundingBox()`, `GetNodesRawBoundingBox()`, `GetNodesName() → List<String>`, `SetNodesName(List<String>)`
- `Query(NodeFilter)`, `Query(QueryCondition)`
- `LoadNodeDefaultProperties(...)`, `UnloadNodeDefaultProperties(...)`, `IsNodeDefaultPropertiesLoaded(...)`

---

## Camera Class

### Properties
- `ProjectionType ProjectionType { get/set }` — Perspective(0), Orthographic(1)
- `CameraUpAxis UpAxis { get/set }`
- `CameraState State { get/set }`
- Lock flags: `IsCameraLocked`, `IsRotationLocked`, `IsTranslationLocked`, `IsZoomLocked`, `IsPivotEnabled`

### Methods
- `Initialize()`, `Initialize(CameraDirection)`
- `SetCameraDirection(CameraDirection)` — Front(0), Back(1), Left(2), Right(3), Top(4), Bottom(5), ISO(6), ShipISO(7), FrontUp(8)
- `Fit()` (many overloads: BoundingBox3, List<Node>, QueryResult, with margin/zoom/duration)
- `Translate(Vector3, TimeSpan)`, `Translate(List<Node>, TimeSpan)`, `Translate(QueryResult, TimeSpan)`
- `SetCameraState(CameraState, TimeSpan)`, `SetEyePosition(Vector3)`, `SetPivotPosition(Vector3)`
- `ToScreenPosition(Vector3) → Vector3`, `ToWorldPosition(Vector3) → Vector3`
- `ZoomToRegion(...)`, `ZoomToRegionInteractively(...)`, `ZoomToRegionNearestDepth(...)`, `ZoomToRegionNearestDepthInteractively(...)`

---

## Markup Managers

### NoteManager
- `CreateSurfaceNote(text, textPos, targetPoint)`, `CreateSurfaceNoteInteractively(...)`
- `CreatePositionNote(text, textPos)`, `CreatePositionNoteInteractively(...)`
- `CreateScreenNote(text, x, y)`, `CreateScreenNoteInteractively(...)`
- `DeleteNotes(...)`, `SetNotesVisible(...)`, `Export(path)`, `Import(path)`

### MeasureManager
- Interactive: `CreatePointPointDistanceMeasureInteractively(MeasureType)`, `CreatePointsAngleMeasureInteractively()`, `CreatePointsAreaMeasureInteractively()`, `CreatePointPositionMeasureInteractively()`, `CreateDynamicMeasureInteractively()`, etc.
- Direct: `CreateDistanceMeasure(...)`, `CreateAxisDistanceMeasure(...)`, `CreateAngleMeasure(...)`, `CreatePositionMeasure(...)`
- `DeleteMeasures(...)`, `SetMeasuresVisible(...)`, `UpdateMeasureText()`, `Export(path)`, `Import(path)`

### SectionManager
- `CreateSection(SectionType)`, `CreatePlaneSection(SectionDirection, Vector3)`, `CreateBoxSection(SectionDirection, BoundingBox3)`
- `DeleteSections(...)`, `EnableSections(...)`, `FlipSections(...)`, `SetSectionsDirection(...)`, `SetSectionsVisible(...)`
- `Export(path)`, `Import(path)`, `UpdateRenderingSpace()`

### SnapshotManager
- `CreateSnapshot(text, bool captureUI)`, `CloneSnapshot(snapshot, text)`
- `DeleteSnapshots(...)`, `Export(path)`, `Import(path)`

### DecalManager
- `CreateImageDecal(image, w, h, pos, normal, up)`, `CreateImageDecalInteractively(image, w, h)`
- `CreateTextDecal(text, color, w, h, pos, normal, up)`, `CreateTextDecalInteractively(text, color, w, h)`
- `DeleteDecals(...)`, `SetDecalsVisible(...)`, `Export(path)`, `Import(path)`

### SketchManager
- `CreateSketchInteractively(SketchType)`, `CreateTextSketchInteractively(text)`
- `DeleteSketches(...)`, `DeleteSketchInRegionInteractively()`

---

## Other Key Classes

### SelectionManager
- `ActivateBoxSelection(bool isExtended, bool shouldRepeat)`, `DeactivateBoxSelection()`
- `SelectAllNodes(bool)`, `InvertSelectionAllNodes()`
- `BeginGeometrySnapPicking() → GeometrySnapPickingController`
- `SelectSpatialPosition(...)`, `SelectSpatialSpace(BoundingBox3)`
- `IsFaceSelectionEnabled { get/set }`

### CommandManager
- `Undo()`, `Redo()`, `ClearCommandHistory()`, `Lock()`, `Unlock()`
- `CanUndo { get }`, `CanRedo { get }`

### ViewManager
- `View View { get }`, `ActiveView { get/set }`, `Views`, `SubViews`
- `CreateSubView() → View`, `DeleteSubView(View)`
- OpenGL info: `OpenGLMajorVersion`, `OpenGLMinorVersion`, `GlslMajorVersion`, `GlslMinorVersion`
- `RenderViews()`, `LockRenderViews()`, `UnlockRenderViews()`, `StopRenderViews()`

### ShapeManager
- `CreatePointShape(...)`, `CreateLineSegmentShape(...)`, `CreatePolylineShape(...)`, `CreateCircleShape(...)`, `CreateRectangleShape(...)`, `CreateTriangleShape(...)`
- `DeleteShapes(...)`, `Shapes { get }`

### SpaceManager
- `CreateBoxSpace(name, BoundingBox3)`, `DeleteSpace(...)`, `DeleteSpaces(...)`
- `SelectSpaceInteractively(bool)`, `SelectSpaces(...)`, `SetSpacesColor(...)`, `SetSpacesVisible(...)`
- `IsManipulatorEnabled`, `IsNameVisible`, `Spaces`

### GridManager
- `CreateGrid()`, `CreateGridFromAvevaMarineGridFile(path)`, `CreateGridFromTribonGridFile(path)`
- `DeleteAllGrids()`, `Export(path)`, `Import(path)`

### AnimationManager
- `CreateAnimation(name) → Animation`, `DeleteAnimation(animation)`
- `ActiveAnimation`, `Animations`

### InterferenceChecker
- `CheckInterferenceAsync(InterferenceCheckTask)`, `CancelInterferenceCheckAsync()`
- `ShowInterferenceItem(item, color1, color2, changeColor, drawSymbol, drawInfo)`, `HideAllInterferenceItems()`
- Events: `InterferenceCheckCompleted`, `InterferenceCheckProgressChanged`, `InterferenceCheckCancelled`

### CompareUtil
- `Compare(NodeCompareMethod, Node, Node)`, `CompareAsync(...)`
- `ShowResult(node1ExclusiveColor, node2ExclusiveColor, identicalColor)`, `Reset()`
- `CancelCompareAsync()`

### SettingsManager
- Sub-settings: `Cache`, `Command`, `Decal`, `Grid`, `Interference`, `Measure`, `Note`, `Section`, `Shape`, `Sketch`, `Space`, `UI`, `View`
- `Load()`, `Load(path)`, `LoadDefault()`, `Save()`, `Save(path)`, `Apply()`

### LocalizationManager
- `Load(String path, String languageCode) → bool`
- `SaveTemplate(String path) → bool`

### LicenseAuthenticator
- `AuthenticateByFile(ProductCode, path)`, `AuthenticateByServer(ProductCode, ip, port)`, `AuthenticateByToken(ProductCode, token)`
- `IsAuthenticated`, `Method`, `Result`, `Dispose()`

---

## Key Enums

- **NodeType**: Assembly(0), Part(1), Body(2), BodySet(3), Face(4), Unknown(255)
- **NodeFilter**: Root(0), All(1), LockedDeselected(2), DirectSelected(3), Selected(4), Deselected(5), SelectedLeaf(6), DeselectedLeaf(7), SelectedRoot(8), DeselectedRoot(9)
- **NodeSelectionState**: Deselected(0), DirectSelected(1), IndirectSelected(2), LockedDeselected(3)
- **QueryNodeType** (flags): Assembly(1), Part(2), Body(4), BodySet(8), Face(16)
- **QueryBoundingBoxRelation** (flags): Disjoint(1), Touch(2), Equal(4), Contain(8), Within(16), Overlap(32)
- **NodeAttributeQueryConditionOperator**: Match(0), NotMatch(1), GreaterThan(2), GreaterThanOrEqual(3), LessThan(4), LessThanOrEqual(5), Defined(6), Undefined(7)
- **RenderingMode**: Shaded(0), Wireframe(1), VisibleWireframe(2)
- **ProjectionType**: Perspective(0), Orthographic(1)
- **CameraDirection**: Front(0), Back(1), Left(2), Right(3), Top(4), Bottom(5), ISO(6), ShipISO(7), FrontUp(8)
- **MeasureType**: Position(1), CrossPosition(2), Distance(3), XAxisDistance(4), YAxisDistance(5), ZAxisDistance(6), XYZAxisDistance(7), MinDistance(8), MaxDistance(9), Radius(10), Diameter(11), Angle(12), Area(13), Circumference(14)
- **NoteType**: Surface(1), Position(2), Screen(3)
- **SectionType**: Plane(0), Box(1)
- **ProductCode**: VIZCore3DX_NET(69), VIZZARDX_Manager(70), VIZZARDX_Standard(76), VIZZARDX_Trial(77)
- **AuthenticationResult**: Success(1), NetworkDown(3), Expiration(5), FileNotFound(17), etc.

---

## Structs

- `Vector2(X, Y)`, `Vector3(X, Y, Z)`, `Color3(R, G, B)`, `Color4(R, G, B, A)`
- `Matrix4`, `BoundingBox3(Min, Max)`, `Plane3`, `Circle3`, `LineSegment3`, `Rectangle3`, `Triangle3`
- `QueryID`, `BackgroundColorItem`, `ColorMeshVertex`, `TextureMeshVertex`
