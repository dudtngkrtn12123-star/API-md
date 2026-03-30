# VIZCore3DX.NET Manager API Documentation

Extracted from: `D:\API\VIZCore3DX.NET.xml`

**Note:** ReviewManager and UserViewManager were NOT found in the XML file.

---

## 1. VIZCore3DX.NET.Manager.ColorManager

**Summary:** Color Manager

### Events

| Event | Description |
|-------|-------------|
| `OnColorChangedEvent` | Object color changed event (after user changes color) |

### Methods

| Method | Description |
|--------|-------------|
| `GetColor(Node node)` | Returns the color of the specified node |
| `SetColor(List<Node> nodes, Color color)` | Sets the color for specified nodes |
| `SetColorForSameNodeName(Dictionary<string, Color> dicColor, bool assemblyOnly, bool visibleOnly)` | Sets color for nodes with matching names |
| `SetColor(Color color)` | Sets color of selected objects |
| `GetColor()` | Returns color of selected objects |
| `ChangeColorDialog()` | Shows color change dialog for selected objects |
| `ChangeAlphaDialog()` | Shows transparency (alpha) change dialog for selected objects |
| `ChangeTransparencyDialog()` | Shows transparency change dialog for selected objects |
| `GetAlpha(List<(int,int)> entrys)` | Returns alpha values for specified objects |
| `GetTransparency(List<(int,int)> entrys)` | Returns transparency values for specified objects |
| `GetAlpha()` | Returns alpha of selected objects |
| `GetTransparency()` | Returns transparency of selected objects |
| `RestoreColor(List<Node> nodes)` | Restores color of specified objects |
| `RestoreColor()` | Restores color of selected objects |
| `RestoreColorAll()` | Restores all colors |
| `Restore()` | Restores color and transparency of selected objects |
| `RestoreAll()` | Restores all colors and transparency |
| `SetAlpha(List<Node> nodes, int alpha)` | Sets transparency for specified objects (0=transparent ~ 100=opaque) |
| `SetTransparency(List<Node> nodes, int transparency)` | Sets transparency for specified objects (0=opaque ~ 100=transparent) |
| `SetAlpha(int alpha)` | Sets transparency for selected objects |
| `SetTransparency(int transparency)` | Sets transparency for selected objects |
| `RestoreAlpha(List<Node> node)` | Restores transparency of specified objects |
| `RestoreTransparency(List<Node> node)` | Restores transparency of specified objects |
| `RestoreAlpha()` | Restores transparency of selected objects |
| `RestoreTransparency()` | Restores transparency of selected objects |
| `RestoreAlphaAll()` | Restores all transparency |
| `RestoreTransparencyAll()` | Restores all transparency |
| `SetColorAndAlpha(List<Node> nodes, Color color, int alpha)` | Sets color and alpha for specified objects |
| `SetColorAndTransparency(List<Node> nodes, Color color, int transparency)` | Sets color and transparency for specified objects |
| `SetVisibleObjectsColor(Color color)` | Sets color for visible models |
| `SetVisibleObjectsAlpha(int alpha)` | Sets alpha for visible models |
| `SetVisibleObjectsTransparency(int transparency)` | Sets transparency for visible models |
| `SetVisibleObjectsColorAndAlpha(Color color, int alpha)` | Sets color and alpha for visible models |
| `SetVisibleObjectsColorAndTransparency(Color color, int transparency)` | Sets color and transparency for visible models |
| `GetTransparencyColor(Color color, int transparency)` | Returns color with transparency applied |

---

## 2. VIZCore3DX.NET.Manager.FindManager

**Summary:** Find Manager

### Methods

| Method | Description |
|--------|-------------|
| `QuickSearch(List<string> keyword, bool joinCondition, bool assemblyOnly, bool visibleOnly, bool selectedNodeOnly, bool fullMatch)` | Quick search by keyword list. joinCondition: True=AND, False=OR |
| `QuickSearch(string name, bool assemblyOnly, bool visibleOnly, bool selectedNodeOnly, bool fullMatch)` | Quick search by single name |
| `QuickSearch(List<Node> resultData, List<string> keyword, bool joinCondition, bool assemblyOnly, bool visibleOnly, bool selectedNodeOnly, bool fullMatch)` | Re-search within previous results |
| `QuickSearch(string name, bool fullMatch)` | Search for nodes by name |
| `QuickSearchFromBoundBox(Node node, Axis axis, float size, float startOffset, float xOffset, float yOffset, float zOffset)` | Search based on bounding box relative to a node |
| `ShowQuickSearchDialog()` | Shows the quick search dialog |
| `GetOutsidePart(bool selection)` | Finds outer hull parts |
| `GetOutsideLeafAssembly()` | Finds outer hull parts (leaf assembly level) |
| `GetFunctionGroup(string apiKey)` | Returns model grouping data by function type |

---

## 3. VIZCore3DX.NET.Manager.FrameManager

**Summary:** Frame Manager (Ship Grid / Coordinate System)

### Properties

| Property | Description |
|----------|-------------|
| `Filter` | Filter String |
| `Visible` | Frame Visible |
| `ShowNumber` | Show Number |
| `ShowNumberAllStep` | Show all frame numbers (auto-hide disabled) |
| `BringToFront` | Display coordinate system in front of model |
| `HasFrame` | Whether coordinate system is loaded |
| `ShowOddNumber` | Show odd-numbered frames |
| `ShowEvenNumber` | Show even-numbered frames |
| `AutoFitSectionBox` | Fit to section box |
| `Resizable` | Enable resize (requires ShowCustomSize) |
| `ShowCustomSize` | Show custom size |
| `XAxisFramePositionPrefix` | X-axis coordinate Position Prefix |
| `YAxisFramePositionPrefix` | Y-axis coordinate Position Prefix |
| `ZAxisFramePositionPrefix` | Z-axis coordinate Position Prefix |
| `XAxisFrameIDPrefix` | X-axis coordinate ID Prefix |
| `YAxisFrameIDPrefix` | Y-axis coordinate ID Prefix |
| `ZAxisFrameIDPrefix` | Z-axis coordinate ID Prefix |
| `GridSpace` | Grid Area |
| `GridSpaceMode` | Grid Area Mode |

### Methods

| Method | Description |
|--------|-------------|
| `Open(string file)` | Opens a Frame (SHIP GRID) file |
| `ExportXml(string path)` | Export to XML |
| `ExportJson(string path)` | Export to JSON |
| `ExportXmlDialog()` | Export XML dialog |
| `ExportJsonDialog()` | Export JSON dialog |
| `OpenFileDialog()` | Show open file dialog |
| `OpenUri(string uri)` | Open Frame from URI |
| `OpenStream(byte[] stream)` | Open Frame from stream data |
| `GetPosition(Axis axis, string keyword)` | Returns position of frame coordinate (e.g., "FR20+100") |
| `GetPosition(Axis axis, string label, int gridId, float offset)` | Returns frame coordinate position |
| `GetSnapString(Axis axis, int point)` | Converts position to frame format string (e.g., "FR7+100") |
| `GetSnap(Axis axis, int point)` | Converts position to FrameItem |
| `GetFrame(Vertex3D point)` | Returns Frame info for a 3D coordinate |
| `GetGridItems(Axis axis)` | Returns grid items for specified axis |
| `BeginUpdate()` | Begin creating frame via API |
| `EndUpdate()` | End frame creation process |
| `AddGridLine(Axis axis, int gridId, float offset)` | Add grid line (call between BeginUpdate/EndUpdate) |
| `UpdateGridAxisName(Axis axis, string label)` | Change grid axis name |
| `GetFilePathFromVIZXML()` | Get frame file path from VIZXML |
| `GetVisibleFlagFromVIZXML()` | Get frame visible flag from VIZXML |
| `GetFilePath()` | Get currently loaded frame file path |
| `Clear()` | Clear frame data |
| `ReDraw()` | Redraw frame |
| `GetStyle()` | Returns default frame style |
| `SetStyle(FrameStyle style)` | Sets default frame style |

---

## 4. VIZCore3DX.NET.Manager.LicenseManager

**Summary:** License Manager

### Properties

| Property | Description |
|----------|-------------|
| `LicenseMethod` | License authentication type |
| `AuthenticationTime` | Initial authentication time |
| `Product` | Authenticated product |

### Methods

| Method | Description |
|--------|-------------|
| `IsAuthentication()` | Returns True if authenticated |
| `LicenseFile(string path)` | Set license file (*.lic) |
| `LicenseFile(string path, Products product)` | Set license file with product specification |
| `ReconnectServer()` | Reconnect to license server using existing connection info |
| `LicenseServer(string ip, int port)` | Set license server |
| `LicenseServer(string ip, int port, Products product)` | Set license server with product specification |
| `DisconnectServer()` | Disconnect from license server |
| `GetLicenseServerCurrentStatus()` | Get license server current info |
| `GetLicenseServerCurrentStatus(int)` | Get license server current info (overload) |
| `GetLicenseServerProducts()` | Get license server product information |

---

## 5. VIZCore3DX.NET.Manager.ModelManager

**Summary:** VIZCore3DX.NET Model Manager

### Nested Enums

**FileVersion:** `V203`, `V204`, `V208`, `V303`, `V304`

**SimplifiedUnit:** `TRIANGLE_MESH`, `TRIANGLE_SET_MESH`

**ExcludeHiddenObjects:** `NONE`, `EXPORT_HIDDEN`, `EXPORT_VISIBLE`

### Events

| Event | Description |
|-------|-------------|
| `OnModelOpenedEvent` | Model opened event |
| `OnModelClosedEvent` | Model closed event |
| `OnModelProgressChangedEvent` | Model load progress changed event |
| `OnStreamProgressChangedEvent` | Stream progress changed event |

### Properties

| Property | Description |
|----------|-------------|
| `OpenFilter` | Open Filter string |
| `AddFilter` | Add Filter string |
| `SaveFilterVIZX` | VIZX save filter |
| `SaveFilterVIZXML` | VIZXML save filter |
| `SaveFilter` | VIZX save filter |
| `ExportFilter` | Export Filter |
| `EnableBody` | Body node usage flag |
| `Security` | Model Security manager |
| `SpaceSearch` | Space Search |
| `Models` | Model Data |
| `Count` | Number of loaded model files |
| `Files` | List of loaded model files (path + filename) |
| `OpenMergeStructureMode` | Node merge option when opening model (set before open, restore after) |
| `SaveMergeStructureMode` | Node merge option when saving model (set before save, restore after) |
| `GenerateEdgeData` | Generate Edge data on model open (set before open) |
| `EnableUndoRedo` | Undo/Redo enable (default: False) |
| `UncheckToUnload` | Auto unload model |
| `ReadNormalCylinderSide` | Normal cylinder quality (12-36, default: 12) |
| `ReadSmallCylinderSide` | Small cylinder quality (6-36, default: 6) |
| `MeshCount` | Loaded mesh count (-1 if not loaded) |
| `BoundBox` | Model bounding box |
| `ModelNodeStatus` | Model node information |
| `ModelDataChanged` | Model data changed flag |
| `DgnQuality` | DGN Quality (0-8, default: 0) |
| `AllowDuplicateModel` | Allow duplicate models |
| `PrimitiveDataReadWrite` | Primitive data read/write option |
| `BodyToPart` | Body to Part conversion option (default: False) |
| `RemoveNodeNameSlashOption` | Remove leading slash from node names (default: False) |
| `FileSetStatus` | Model file-set status |
| `KeyAttributeName` | Key attribute name (for snapshot/markup export/import) |

### Methods

| Method | Description |
|--------|-------------|
| `NewEmptyModel(string name)` | Creates an empty model. Returns node index |
| `Contains(string name, CompareOption option)` | Check model file duplication |
| `Close()` | Close model |
| `IsOpen()` | Returns True if model is open |
| `IsOpen(string file)` | Returns True if specified model file is open |
| `IsOpenByName(string name, CompareOption option)` | Check if model is open by name |
| `IsAllowFileFormat(string file, bool alert)` | Check if file format is supported |
| `Open(string file)` | Open model from file path |
| `OpenUri(string uri)` | Open model from URI |
| `OpenUri(string name, string uri)` | Open model from URI with name |
| `OpenStream(StreamData stream)` | Open model from StreamData |
| `OpenStream(string name, byte[] buffer)` | Open model from byte array stream |
| `OpenFileDialog()` | Show open file dialog |
| `LoadNodeDefaultProperties()` | Load node properties (color, surface area, volume, COG) |
| `Add(List<string> files)` | Add models from file list |
| `Add(List<string> files, bool updateData)` | Add models with update option |
| `Add(List<string> files, out Dictionary<string, Node> addedNodes)` | Add models, returns added nodes |
| `Add(List<string> files, out Dictionary<string, Node> addedNodes, bool updateData)` | Add models with update and output |
| `Add(string[] files)` | Add models from string array |
| `Add(string[] files, bool updateData)` | Add models with update option |
| `Add(string[] files, out Dictionary<string, Node> addedNodes)` | Add models, returns added nodes |
| `Add(string[] files, out Dictionary<string, Node> addedNodes, bool updateData)` | Add models with update and output |
| `AddStream(List<StreamData> items)` | Add models from stream data list |
| `AddStream(List<StreamData> items, bool updateData)` | Add stream with update option |
| `AddStream(List<StreamData> items, out Dictionary<string, Node> addedNodes, bool updateData)` | Add stream, returns added nodes |
| `BeginStream()` | Begin stream loading |
| `AddStream(StreamData stream)` | Add single stream data |
| `EndStream()` | End stream loading |
| `AddStreamFileDialog()` | Show add stream file dialog |
| `AddFileDialog()` | Show add model dialog |
| `Append(List<string> files)` | Append models |
| `Append(List<string> files, bool updateData)` | Append models with update |
| `Append(List<string> files, out Dictionary<string, Node> appendedNodes, bool updateData)` | Append with output |
| `Append(string[] files)` | Append models from array |
| `Append(string[] files, bool updateData)` | Append with update |
| `Append(string[] files, out Dictionary<string, Node> appendedNodes, bool updateData)` | Append with output |
| `AppendStream(List<StreamData> stream)` | Append from stream |
| `AppendStream(List<StreamData> stream, bool updateData)` | Append stream with update |
| `AppendStream(List<StreamData> stream, out Dictionary<string, Node> appendedNodes, bool updateData)` | Append stream with output |
| `AppendFileDialog()` | Show append file dialog |
| `SaveVIZX(string file)` | Save model as VIZX |
| `SaveVIZXML(string file)` | Save model as VIZXML |
| `SaveAsVIZX(string file)` | Save As VIZX |
| `SaveAsVIZXML(string file)` | Save As VIZXML |
| `Save(SaveFileType type, string file, bool saveAs)` | Save model |
| `SaveFileDialog()` | Show save dialog |
| `SaveAsFileDialog()` | Show save-as dialog |
| `SaveDuplicate(SaveFileType type, string file, bool saveAs)` | Save model with duplicates |
| `ExportModelDialog()` | Export model dialog |
| `ExportStructureDialog()` | Export structure dialog |
| `ExportStructure(string, bool, bool, bool, bool)` | Export structure |
| `ExportOutsideDialog(List<Node> nodes)` | Export outside dialog |
| `ExportNode(int index, string path)` | Export single node to file |
| `ExportNodeDialog(int index)` | Export node dialog (by index) |
| `ExportNodeDialog(Node node)` | Export node dialog (by node) |
| `ExportNodesDialog(List<Node> nodes)` | Export multiple nodes dialog |
| `ExportNodes()` | Export selected nodes |
| `ExportNodes(string path)` | Export selected nodes to path |
| `ExportNodes(string path, List<Node> nodes)` | Export specified nodes to path |
| `ExportVIZX(string file)` | Export as VIZX |
| `ExportVIZX(string file, List<Node> node)` | Export specified nodes as VIZX |
| `ExportVIZ(string file, ModelExportFilter filter)` | Export filtered objects as VIZ |
| `ExportVIZ(string file, List<int> index)` | Export specified objects as VIZ |
| `ExportVIZXML(string file)` | Export as VIZXML |
| `ExportVIZM(string file)` | Export as VIZM (Mobile) |
| `ExportVIZW(string file)` | Export as VIZW (Web) |
| `MergeSingleNode(string input, string output)` | Merge model into single node |
| `ExportObjDialog()` | Export as OBJ dialog |
| `ExportObj(string file)` | Export as OBJ |
| `ExportObj(string file, ModelExportFilter filter)` | Export filtered as OBJ |
| `ExportObj(string file, List<int> index)` | Export specified as OBJ |
| `ExportObj(string file, List<Node> node)` | Export nodes as OBJ |
| `ExportSTL(string file, ExportStlFileType type)` | Export as STL |
| `ExportSTL(string file, ExportStlFileType type, ModelExportFilter filter)` | Export filtered as STL |
| `ExportSTL(string file, ExportStlFileType type, List<int> index)` | Export specified as STL |
| `ExportIdtf(string file)` | Export as IDTF |
| `ExportIdtf(string file, ModelExportFilter filter)` | Export filtered as IDTF |
| `ExportIdtf(string file, List<int> index)` | Export specified as IDTF |
| `ExportIdtf(string file, List<Node> node)` | Export nodes as IDTF |
| `ExportU3D(string file)` | Export as U3D |
| `ExportU3D(string file, ModelExportFilter filter)` | Export filtered as U3D |
| `ExportU3D(string file, List<int> index)` | Export specified as U3D |
| `ExportU3D(string file, List<Node> node)` | Export nodes as U3D |
| `ExportFileDialog(bool showFileInExplorer)` | Export file dialog |
| `GetModelInformation()` | Get model information |
| `ConvertToVIZ(string input, string output, bool edge, FileVersion ver, bool showFileInExplorer)` | Convert CAD to VIZ format |
| `MergeToVIZ(List<string> input, string output, FileVersion ver, bool showFileInExplorer)` | Merge multiple VIZ files into one |
| `ConvertToVIZWithAttribute(string input, string output, List<string> includeKey, List<string> excludeKey, string attributePath, bool showFileInExplorer)` | Convert CAD to VIZ with attributes |
| `ConvertFileDialog(bool showFileInExplorer)` | Convert file dialog |
| `ConvertToVIZ(string input, string mergeFilter, string output, bool showFileInExplorer)` | Convert with merge filter |
| `ExportSimplifiedModel(...)` | Export simplified model (multiple overloads with various BoundBox, mesh limit, quality options) |
| `ExportVIZM(string input, string output, bool showFileInExplorer)` | VIZ to VIZM |
| `ExportVIZW(string input, string output, bool showFileInExplorer)` | VIZ to VIZW |
| `ConvertToVIZW(string input, string output, bool viz, int triangleMeshCount, LogKind log, bool remainsaveviz)` | Convert to VIZW |
| `ConvertToVIZW(string input, string output)` | Convert to VIZW (simple) |
| `ConvertToVIZW(string input)` | Convert to VIZW (single path) |
| `ClearAttribute(string input, string output, bool showFileInExplorer)` | Remove attribute info from VIZX |
| `ExportAttribute(string input, string output, bool showFileInExplorer)` | Export attributes as metadata |
| `SetModelDataChanged()` | Set model data changed flag |
| `SetDgnDeviationDialog()` | Set DGN Deviation dialog |
| `SetMergeNodeRuleFile(string file)` | Set XML rule file for node merging |
| `ClearMergeNodeRuleFile()` | Clear merge node rule file |
| `SetModelMatrix(float[] matrix)` | Set model matrix (4x4) |
| `ExportMarkupJson(string path, bool includeNotes, bool includeMeasures, bool includeSections, bool includeSnapshots, bool includeGridSystem)` | Export markup as JSON |
| `ExportMarkupJsonDialog(bool, bool, bool, bool, bool)` | Export markup JSON dialog |
| `ImportMarkupJson(string path, bool, bool, bool, bool, bool)` | Import markup from JSON |
| `ImportMarkupJsonDialog(bool, bool, bool, bool, bool)` | Import markup JSON dialog |
| `GetModelBoundBox(string path)` | [Static] Get BoundBox from VIZX file |
| `GetModelThumbnail(string path)` | [Static] Get thumbnail from VIZ file header |
| `GetModelThumbnail(string path, CameraDirection dir, int width, int height)` | Generate and return model thumbnail |
| `GetModelNodeThumbnail(string path, CameraDirection dir, int width, int height)` | Generate per-node thumbnails |
| `GetModelStructure(string path, bool includeBody)` | Get structure from VIZ file |
| `FireProgressEvent(ModelProgressModes mode, int progress)` | Fire progress event |

---

## 6. VIZCore3DX.NET.Manager.ModelTreeManager

**Summary:** ModelTree Manager

### Events

| Event | Description |
|-------|-------------|
| `OnModelTreeContextMenuOpeningEvent` | Model Tree Context Menu Opening Event |
| `OnModelTreeMouseDownEvent` | Model Tree Mouse Down Event |
| `OnModelTreeMouseUpEvent` | Model Tree Mouse Up Event |
| `OnModelTreeNodeVisibleChangedEvent` | Model Tree Node Visible Changed Event |

### Properties

| Property | Description |
|----------|-------------|
| `Handle` | ModelTree Handle |
| `Handler` | ModelTree Handler |
| `HorizontalScroll` | ModelTree Horizontal Scroll |
| `VerticalScroll` | ModelTree Vertical Scroll |
| `Developer` | Developer mode (shows NodeIndex/NodeID in tree text) |

### Fields

| Field | Description |
|-------|-------------|
| `ContextMenu` | ModelTree ContextMenu |

### Methods

| Method | Description |
|--------|-------------|
| `SetContextMenu(ModelTreeContextMenuKind kind, ContextMenuStrip contextMenu)` | Set ModelTree context menu |
| `GetContextMenu(ModelTreeContextMenuKind kind)` | Get ModelTree context menu |
| `Expand(Node node)` | Expand ModelTree node (top-down) |
| `Collapse(Node node)` | Collapse ModelTree node |
| `Lock(List<Node> items)` | Lock ModelTree nodes |
| `Lock(List<int> index)` | Lock ModelTree nodes by index |
| `Unlock(List<Node> items)` | Unlock ModelTree nodes |
| `Unlock(List<int> index)` | Unlock ModelTree nodes by index |
| `Focus(Node item)` | Focus on ModelTree node |
| `Focus(int index)` | Focus on ModelTree node by index |
| `FormByMousePoistion()` | Returns node at current mouse position |
| `Refresh()` | Refresh Model Tree control |
| `Rebuild()` | Rebuild Model Tree |

---

## 7. VIZCore3DX.NET.Manager.Object3DManager

**Summary:** Object3D Manager

### Nested Enum: NodeEventKind

`CREATE_NODE`, `DELETED_NDOE`, `SHOW_CHANGED_NODE`, `SELECTION_CHANGED_NODE`, `COLOR_CHANGED_NODE`, `ALPHA_CHANGED_NODE`, `TRANSFORMED_NODE`

### Events

| Event | Description |
|-------|-------------|
| `OnObject3DVisibleChangedEvent` | Object3D visible changed event |
| `OnNodeEvent` | Node event (create, delete, show change, etc.) |

### Properties

| Property | Description |
|----------|-------------|
| `Color` | Color Manager sub-object |
| `Transform` | Transform Manager sub-object |
| `GeometryProperty` | Geometry Property sub-object |
| `UDA` | UDA (User Defined Attributes) sub-object |
| `Find` | Find Manager sub-object |
| `LockedHidden` | Locked Hidden manager |
| `LockedSelect` | Locked Select manager |
| `Group` | Group manager |
| `Disassembly` | Disassembly manager |
| `Material` | Material manager |
| `Primitive` | Primitive manager |
| `AllowDeleteObjects` | Allow delete objects |

### Methods (Key selections)

| Method | Description |
|--------|-------------|
| `Show(List<Node> nodes, bool visible)` | Show/hide specified nodes |
| `Show(bool visible)` | Show/hide selected objects |
| `Select(List<Node> nodes, bool selection)` | Select/deselect specified nodes |
| `Select(bool selection)` | Select/deselect all |
| `FromScreen(...)` | Get objects from screen area (multiple overloads) |
| `HitTest(int x, int y)` | Hit test at screen position |
| `FromBox(BoundBox3D box)` | Get objects within bounding box |
| `SelectByBox(BoundBox3D box)` | Select objects within bounding box |
| `FromFilter(Object3dFilter filter)` | Get objects by filter |
| `FromDepth(int depth, bool selection)` | Get objects at tree depth |
| `GetNodeNameMap(...)` | Get node name mappings (multiple overloads) |
| `GetNodes(...)` | Get nodes by various criteria |
| `FromEntry(int entityId, int index)` | Get node from entry |
| `FromIndex(int index)` | Get node from index |
| `GetSelectedIndexInSelectedOrder()` | Get selected indices in selection order |
| `GetSelectedNodeInSelectedOrder()` | Get selected nodes in selection order |
| `GetChildObject3d(Node node)` | Get child objects |
| `GetNodePath(Node node)` | Get node path |
| `GetNodeStructure(Node node)` | Get node structure |
| `GetParentNode(Node node)` | Get parent node |
| `GetMeshCount(Node node)` | Get mesh count for node |
| `FromZone(...)` | Get objects from zone (overloads) |
| `ShowSearchForSpaceDialog()` | Show space search dialog |
| `DeleteSelectedObject3D()` | Delete selected objects |
| `Delete(List<Node> nodes)` | Delete specified nodes |
| `Rename(Node node, string name)` | Rename node |
| `ReplaceName(...)` | Replace text in node names |
| `RemoveNodeWithoutBody()` | Remove nodes without bodies |
| `RemoveBodyWithoutShape()` | Remove bodies without shapes |
| `RemoveObjectsWithDuplicateNames()` | Remove duplicate named objects |
| `CopyNodeNameToClipboard()` | Copy node name to clipboard |
| `GetEdgeVertex(...)` | Get edge vertex data |
| `GetOsnapPoint(...)` | Get OSNAP point |
| `GetSurfaceVertexClosestToModelCenter(...)` | Get surface vertex closest to model center |
| `DuplicateNode(...)` | Duplicate node |
| `CopyNodes(...)` | Copy nodes |
| `GetNodeKind(Node node)` | Get node kind |
| `IsChildObject3d(...)` | Check if node is child |
| `GetNodeCount()` | Get total node count |
| `GetPartialNode(...)` | Get partial node data |
| `FillNodeData(...)` | Fill node data |
| `GetBodyCount(...)` | Get body count |
| `ShowPrimitiveDialog()` | Show primitive dialog |
| `GetAssemblyBrowserControl(...)` | Get assembly browser control |
| `ShowAssemblyBrowserDialog(...)` | Show assembly browser dialog |
| `LockObjects(...)` | Lock objects |
| `GetBoundBox(...)` | Get bounding box (multiple overloads) |
| `GetCenter(...)` | Get center point |
| `MergeAssembly(...)` | Merge assembly |
| `SplitObjects(...)` | Split objects |

---

## 8. VIZCore3DX.NET.Manager.SectionManager

**Summary:** Section Manager (Cross-section / Clipping)

### Nested Enums

- **SectionTypes**: Section type classifications
- **AlignTypes**: Alignment type classifications
- **ClippingTypes**: Clipping mode classifications
- **HandleTypes**: Handle type classifications
- **OPENGL_EXPORT2D_CARLINE_COORD_TYPE**: 2D export coordinate type
- **OPENGL_EXPORT2D_CARLINE_SHAPE_TYPE**: 2D export shape type
- **OPENGL_EXPORT2D_ZERO_POINT_KIND**: 2D export zero point kind
- **OPENGL_EXPORT2D_VIEW_POS**: 2D export view position
- **EventType**: Section event types
- **HandleEventTypes**: Handle event types

### Events

| Event | Description |
|-------|-------------|
| `OnSectionEvent` | Section event |
| `OnSectionHandleEvent` | Section handle event |
| `OnSectionBeforeAddEvent` | Before section add event |
| `OnSectionAfterAddEvent` | After section add event |

### Properties

| Property | Description |
|----------|-------------|
| `MoveSectionByFrameGrid` | Move section by frame grid |
| `ShowSectionLine` | Show section line |
| `ShowSectionPlane` | Show section plane |
| `ShowSectionLineColor` | Section line color |
| `ShowSectionFill` | Show section fill |
| `ShowSectionFillPlaneColor` | Section fill plane color |
| `SectionFillPlaneColor` | Section fill plane color value |
| `EnableAsyncSectionGeomery` | Enable async section geometry |
| `Sections` | Sections collection |
| `Clipping` | Clipping manager |
| `SelectedItem` | Selected section item |
| `EnableSectionPlaneRotationXY` | Enable XY plane rotation |
| `EnableSectionPlaneRotationYZ` | Enable YZ plane rotation |
| `EnableSectionPlaneRotationZX` | Enable ZX plane rotation |

### Methods

| Method | Description |
|--------|-------------|
| `Align(...)` | Align section |
| `FromID(int id)` | Get section from ID |
| `PlaneByFromID(int id)` | Get section plane from ID |
| `Add(...)` | Add section (multiple overloads) |
| `AddBox(...)` | Add box section (multiple overloads) |
| `AddInBox(...)` | Add section inside box (multiple overloads) |
| `Select(...)` | Select section (overloads) |
| `Deselect()` | Deselect section |
| `Delete(...)` | Delete section (overloads) |
| `Clear()` | Clear all sections |
| `ShowAll()` | Show all sections |
| `Show(...)` | Show/hide section (overloads) |
| `EnableAll()` | Enable all sections |
| `Enable(...)` | Enable/disable section (overloads) |
| `SetClipping(...)` | Set clipping mode (overloads) |
| `GetClipping(...)` | Get clipping mode (overloads) |
| `GetDirection(...)` | Get section direction |
| `InvertDirection(...)` | Invert section direction |
| `ShowHandle(...)` | Show section handle |
| `SetBoxSize(...)` | Set box size (overloads) |
| `SetBoxPlaneSize(...)` | Set box plane size |
| `SetCenter(...)` | Set section center (overloads) |
| `GetCenter(...)` | Get section center |
| `GetAxisRatePosition(...)` | Get axis rate position |
| `GetIndex(...)` | Get section index |
| `IsClipedPosition(...)` | Check if position is clipped (overloads) |
| `GetGeometryProperty(...)` | Get geometry property (overloads) |
| `SetMultiSectionListAxisRatePosition(...)` | Set multi-section list axis rate position |
| `UpdateSectionName(...)` | Update section name |
| `GetComments(...)` | Get section comments |
| `GetCommentCount(...)` | Get comment count |
| `AddComment(...)` | Add comment |
| `DeleteComment(...)` | Delete comment |
| `ClearComment(...)` | Clear comments |
| `GetSectionNode(...)` | Get section node (overloads) |
| `GetNormal(...)` | Get section normal vector |
| `GetClippedEdge(...)` | Get clipped edge |
| `ExportVIZX(...)` | Export section as VIZX (multiple overloads) |
| `EnableSectionPlaneRotation(...)` | Enable section plane rotation (overloads) |
| `GetSectionControl()` | Get section control |
| `ShowSectionDialog()` | Show section dialog |
| `GetStyle()` | Get section style |
| `SetStyle(...)` | Set section style |

---

## 9. VIZCore3DX.NET.Manager.SelectionBoxManager

**Summary:** SelectionBox Manager

### Events

| Event | Description |
|-------|-------------|
| `OnSelectionBoxDragEvent` | SelectionBox pick and drag |
| `OnSelectionBoxSelectedEvent` | SelectionBox selected |
| `OnSelectionBoxAddSelectionEvent` | SelectionBox select and select |
| `OnSelectionBoxDeselectedEvent` | SelectionBox deselected |
| `OnSelectionBoxDeletedEvent` | SelectionBox deleted |
| `OnSelectionBoxClearedEvent` | SelectionBox cleared |
| `OnSelectionBoxDividedEvent` | SelectionBox divided |
| `OnSelectionBoxMergedEvent` | SelectionBox merged |
| `OnSelectionboxResizedEvent` | SelectionBox resized |
| `OnSelectionBoxGroupItemResizedEvent` | SelectionBox group item resized |

### Properties

| Property | Description |
|----------|-------------|
| `MouseSelectionMode` | Mouse selection mode (default: False) |
| `Items` | SelectionBox list |

### Methods

| Method | Description |
|--------|-------------|
| `Add(Vertex3D min, Vertex3D max, Color face, Color line, string title)` | Add selection box by min/max points |
| `Add(BoundBox3D boundBox, Color face, Color line, string title)` | Add selection box by bounding box |
| `Delete(List<int> id)` | Delete selection boxes |
| `Clear()` | Clear all selection boxes |
| `GetItem(int id)` | Get selection box info |
| `GetCOG(int id, BoundBoxSearchOption option)` | Get center of gravity |
| `Select(int id)` | Select a selection box |
| `Select(bool selection)` | Select/deselect all |
| `Select(List<int> id, bool selection)` | Select/deselect specified boxes |
| `GetSelectedItems()` | Get selected box IDs |
| `SetSelectedFaceColor(Color color)` | Set highlight face color |
| `GetSelectedFaceColor()` | Get highlight face color |
| `SetSelectedLineColor(Color color)` | Set highlight line color |
| `GetSelectedLineColor()` | Get highlight line color |
| `Show(bool visible)` | Show/hide all boxes |
| `Show(int id, bool visible)` | Show/hide specific box |
| `GetVisible(int id)` | Get visibility state |
| `SetFaceColor(int id, Color color)` | Set face color |
| `SetLineColor(int id, Color color)` | Set line color |
| `SetColor(int id, Color face, Color line)` | Set both colors |
| `GetObject3DIndex(int id, BoundBoxSearchOption option, bool visibleOnly)` | Get objects inside box (returns indices) |
| `GetObject3D(int id, BoundBoxSearchOption option, bool includeNodePath)` | Get objects inside box (returns nodes) |
| `SetSize(int id, float minX..maxZ)` | Set box size by coordinates |
| `SetSize(int id, Vertex3D min, Vertex3D max)` | Set box size by points |
| `SetSize(int id, BoundBox3D box)` | Set box size by bounding box |
| `Focus(int id)` | Focus on selection box |
| `GetFocusedItem()` | Get focused box ID |
| `MoveCenterScreen(bool selectedOnly)` | Move box to screen center |
| `SetLabel(int id, string label)` | Set box label |
| `GetLabel(int id)` | Get box label |
| `GetFontColor(int id)` | Get label font color |
| `SetFontColor(int id, Color color)` | Set label font color |
| `SetFontColor(Color color)` | Set all labels font color |
| `GetFontSize(int id)` | Get label font size |
| `SetFontSize(int id, SelectionBoxFontSize size)` | Set label font size |
| `SetFontSize(SelectionBoxFontSize size)` | Set all labels font size |
| `ShowLabel(int id, bool visible)` | Show/hide label |
| `ShowLabel(bool visible)` | Show/hide all labels |
| `GetLabelVisible(int id)` | Get label visibility |
| `EnableLabel(bool enable)` | Enable/disable all labels |
| `EnableLabel(int id, bool enable)` | Enable/disable specific label |
| `GetEnableLabel(int id)` | Get label enable state |
| `SetTitle(int id, string title)` | Set box title |
| `EnableController(bool xAxis, bool yAxis, bool zAxis)` | Enable resize controller per axis |
| `GetControllerStatus()` | Get controller axis status |
| `HitTest(int x, int y)` | Hit test at screen position (-1 if none) |
| `GetTransparencyColor(Color color, int transparency)` | Get color with transparency applied |
| `ExportVIZ(SelectionBox selectionBox, string path, bool keepStructure)` | Export box region as VIZ |
| `ExportVIZ(SelectionBox selectionBox, string path, bool keepStructure, bool visibleOnly)` | Export box region as VIZ (visible only) |
| `ExportVIZ(int id, string path, bool keepStructure)` | Export box region as VIZ (by ID) |
| `ExportVIZ(int id, string path, bool keepStructure, bool visibleOnly)` | Export box region as VIZ (by ID, visible only) |
| `Ungroup()` | Ungroup selection boxes |
| `Grouping(List<int> id)` | Group selection boxes |
| `Grouping(List<int> id, Axis axis)` | Group selection boxes along axis |
| `GetGroup()` | Get group items |
| `Divide(int id, Axis axis)` | Divide selection box along axis |
| `Merge(List<int> id)` | Merge selection boxes |

---

## 10. VIZCore3DX.NET.Manager.SettingManager

**Summary:** Setting Manager

### Methods

| Method | Description |
|--------|-------------|
| `Load()` | Load settings |
| `Load(string path)` | Load settings from specified path |
| `GetSettingItems(string path)` | Get SettingItems from specified path |
| `LoadDialog()` | Load settings dialog |
| `Export()` | Export settings |
| `Export(string path)` | Export settings to specified path |
| `ExportDialog()` | Export settings dialog |

---

## 11. VIZCore3DX.NET.Manager.TransformManager

**Summary:** Transform Manager

### Nested Enum: HandleModes

`Default` (axis + rotate + plane move), `MoveByAxis`, `RotateByAxis`, `MoveByPlane`

### Events

| Event | Description |
|-------|-------------|
| `OnObjectRotatedEvent` | Object rotated event (after user rotation) |
| `OnObjectMovedEvent` | Object moved event (after user move) |
| `OnHandleDragFinishedEvent` | Handle drag finished event |

### Properties

| Property | Description |
|----------|-------------|
| `TranslationInterval` | Move dialog: translation interval (default: 100mm) |
| `TransformAngle` | Rotate dialog: rotation angle (default: 90) |

### Methods

| Method | Description |
|--------|-------------|
| `MoveHandleToSelectedObject3D()` | Move handle center to selected object's center |
| `MoveHandleToPosition(Vector3D position)` | Move handle to specified position |
| `MoveHandleToOsnap()` | Move handle to OSNAP position |
| `GetHandle()` | Get handle |
| `RestoreTransform(List<Node> nodes)` | Restore transform for specified nodes |
| `RestoreTransformAll()` | Restore all transforms |
| `RestoreTransform()` | Restore transform for selected objects |
| `Move(List<Node> nodes, float x, float y, float z, bool zeroBase)` | Move specified objects |
| `Move(Vertex3D vertex, bool zeroBase)` | Move selected objects |
| `IsDifferentTranslation()` | Check if selected objects have different translation |
| `IsDifferentTranslation(List<int> index)` | Check if objects have different translation (by index) |
| `IsDifferentTranslation(List<Node> node)` | Check if objects have different translation (by node) |
| `GetMovedDistance()` | Get moved distance of selected objects |
| `GetMovedDistance(List<int> index)` | Get moved distance (by index) |
| `GetMovedDistance(List<Node> node)` | Get moved distance (by node) |
| `MoveDialog()` | Show move dialog |
| `RotateDialog()` | Show rotate dialog |
| `Rotate(float x, float y, float z, bool zeroBase)` | Rotate selected objects |
| `GetRotatedAngle()` | Get rotated angle |
| `GetRotatedAngle(List<int> index)` | Get rotated angle (by index) |
| `GetRotatedAngle(List<Node> node)` | Get rotated angle (by node) |
| `Rotate(List<Node> nodes, float x, float y, float z, bool zeroBase)` | Rotate specified objects |
| `Rotate(List<Node> node, Vertex3D v1, Vertex3D v2, float angle, bool zeroBase)` | Rotate around axis defined by two points |
| `GetTransfromRotateAround(List<int> node, float x, float y, float z, bool centerOffset)` | Get rotation matrix |
| `GetTransfromRotateAround(List<Node> node, float x, float y, float z, bool centerOffset)` | Get rotation matrix (by node) |
| `MoveTo(List<Node> nodes, float x, float y, float z, bool zeroBase)` | Move to specific position |
| `MoveTo(List<Node> nodes, Vertex3D position)` | Move to position |
| `Transform(List<Node> nodes, Matrix3D matrix, bool zeroBase)` | Apply transform matrix |
| `GetTransform(Node node)` | Get transform matrix for node |
| `MoveToTarget(MovingOptions option)` | Move selected objects by option |
| `MoveToTarget(List<Node> node, MovingOptions option)` | Move specified nodes by option |
| `ShowMatrixDialog()` | Show matrix dialog |
| `Scale(List<Node> node, Vector3D scale)` | Scale objects (from model center) |
| `Scale(List<int> node, Vector3D scale)` | Scale objects by index (from model center) |
| `Scale(List<Node> node, bool nodeCenter, Vector3D scale)` | Scale objects (center option) |
| `Scale(List<int> node, bool nodeCenter, Vector3D scale)` | Scale objects by index (center option) |

---

## 12. VIZCore3DX.NET.Manager.UDAManager

**Summary:** UDA (User Define Attribute/Property) Manager

### Properties

| Property | Description |
|----------|-------------|
| `NavigateToParentNode` | Auto-navigate to parent node UDA |
| `Categories` | All UDA category list |
| `Names` | All UDA name list |

### Methods

| Method | Description |
|--------|-------------|
| `GetNames(string category)` | Get names for a category |
| `FromID(InstanceID id, bool bottomUp)` | Get attributes for object by ID |
| `FromNode(Node node, bool bottomUp)` | Get attributes for object by node |
| `HasKey(InstanceID id, string key)` | Check if attribute key exists |
| `Add(InstanceID id, string category, string key, string val)` | Add attribute to object |
| `Add(int entityId, int index, string category, string key, string val)` | Add attribute by entity/index |
| `Add(int entityId, int index, string category, Dictionary<string,string> property)` | Add multiple attributes |
| `Add(List<InstanceID> id, string category, Dictionary<string,string> property)` | Add attributes to multiple objects |
| `Add(List<InstanceID> id, string category, string key, string val)` | Add single attribute to multiple objects |
| `Add(List<(int,int)> entrys, string category, Dictionary<string,string> property)` | Add attributes by entry list |
| `Add(string category, string key, string val)` | Add attribute to selected objects |
| `UpdateKey(int entityId, int index, string category, string oldKey, string newKey)` | Update attribute key |
| `UpdateKey(string category, string oldKey, string newKey)` | Update attribute key for selected objects |
| `Update(int entityId, int index, string category, string key, string val)` | Update attribute value |
| `Update(string category, string key, string val)` | Update attribute for selected objects |
| `Delete(List<Node> nodes)` | Delete all attributes for nodes |
| `Delete(List<InstanceID> instanceIDs, string category, string key)` | Delete specific key |
| `Delete(int entityId, int index, string category, string key)` | Delete specific attribute |
| `Delete(string category, string key)` | Delete attribute for selected objects |
| `Clear()` | Clear all attributes |
| `GetValues(string category, string name)` | Get values for attribute (by category+name) |
| `GetValues(string key)` | Get values for attribute key |
| `GetCategoryNameValueNodes(string category, string name, string val, bool valueFullMatch)` | Get nodes matching attribute |
| `GetCategoryNameValueNodes(string category, string name, string val)` | Get nodes matching attribute |
| `GetCategoryNameNodes(string category, string name, bool fullMatch)` | Get nodes with attribute name |
| `GetNodes(string key, string val, List<Node> nodes, bool valueFullMatch)` | Get nodes with UDA in subset |
| `GetUDAControl()` | Get UDA control for embedding |
| `ShowUDADialog()` | Show UDA dialog |
| `UpdateUDADialogData()` | Update UDA dialog data |
| `ShowDataToUDADialog(int nodeIndex)` | Show data in UDA dialog |
| `GetUDATreeControl()` | Get UDA tree control |
| `ShowUDATreeDialog()` | Show UDA tree dialog |

---

## 13. VIZCore3DX.NET.Manager.ViewManager

**Summary:** View Manager

### Events

| Event | Description |
|-------|-------------|
| `OnViewContextMenuOpeningEvent` | View context menu opening event |
| `OnViewPreSelectLabelEvent` | View pre-select label event |
| `OnViewDragDrop` | View DragDrop event |
| `OnViewDragEnter` | View Drag Enter event |
| `OnViewDragOver` | View Drag Over event |
| `OnViewDragLeave` | View Drag Leave event |
| `OnViewDefaultMouseDownEvent` | View Default Mouse Down event |
| `OnViewDefaultMouseUpEvent` | View Default Mouse Up event |
| `OnViewDefaultMouseMoveEvent` | View Default Mouse Move event |
| `OnViewDefaultMouseWheelEvent` | View Default Mouse Wheel event |
| `OnViewDefaultMouseDoubleClickEvent` | View Default Mouse Double Click event |
| `OnViewMouseDoubleClickEvent` | View Mouse Double Click event |
| `OnCameraStateChangedEvent` | Camera state changed event |
| `OnViewToolbarViewChangingEvent` | Toolbar view changing event (before) |
| `OnViewToolbarViewChangedEvent` | Toolbar view changed event (after) |

### Fields

| Field | Description |
|-------|-------------|
| `ContextMenu` | View ContextMenu |

### Properties

| Property | Description |
|----------|-------------|
| `ModelShader` | Model Shader |
| `PhongShading` | Phong Shading |
| `EnvironmentLight` | Environment Light |
| `FloorShadow` | Floor Shadow |
| `PlaneReflection` | Plane Reflection |
| `ShadingEffect` | Shading Effect |
| `Ssao` | SSAO (Screen Space Ambient Occlusion) |
| `SilhouetteEdge` | Silhouette Edge |
| `RealtimeShadow` | Realtime Shadow |
| `AntiAliasing` | Anti-aliasing |
| `Handle` | View Handle |
| `Handler` | View Handler |
| `XRay` | XRay manager |
| `Plastic` | Plastic manager |
| `Transparent` | Transparent manager |
| `VertexColor` | VertexColor manager |
| `Message` | Message manager |
| `MarineAxis` | Marine Axis manager |
| `MiniView` | Mini View manager |
| `Preview` | Preview manager |
| `Watermark` | Watermark manager |
| `MouseBasedObjectMove` | Mouse-based object move manager |
| `KeyboardBasedTransform` | Keyboard-based transform manager |
| `ModelComparison` | Model comparison view mode manager |
| `Toolbar` | Toolbar manager |
| `PreSelect` | Pre-Select Option |
| `Ocean` | Ocean View manager |
| `Sky` | Sky View manager |
| `ScreenAxisRotation` | Screen axis rotation manager |
| `Navigation` | Navigation Mode (Pan, Rotate, Orbit, Walk, Fly) |
| `SelectionObject3DType` | Selectable object types |
| `SelectionMode` | Object selection mode (shading, outline, etc.) |
| `SelectionColor` | Object selection highlight color |
| `SelectionOutlineEnabled` | Selection outline enabled |
| `SelectionOutlineColor` | Selection outline color |
| `OverrideColorModeSelectionColor` | Selection color in override color mode |
| `SelectionBoxFillColor` | Selection box fill color |
| `SelectionBoxStrokeColor` | Selection box stroke color |
| `SelectionBoxStrokePattern` | Selection box stroke pattern |
| `SelectionBoxStrokeThickness` | Selection box stroke thickness |
| `ZoomBoxFillColor` | Zoom box fill color |
| `ZoomBoxStrokeColor` | Zoom box stroke color |
| `ZoomBoxStrokePattern` | Zoom box stroke pattern |
| `ZoomBoxStrokeThickness` | Zoom box stroke thickness |
| `Projection` | Projection (Orthographic / Perspective) |
| `RotationAngle` | Rotation angle (screen/axis) |
| `RotationAxis` | Rotation axis |
| `ZoomRatio` | Zoom ratio |
| `EnableAnimation` | Enable/disable animation |
| `EnableLeafAssemblySelection` | Enable/disable leaf assembly selection |
| `EnableAutoFit` | Enable/disable auto-fit |
| `EnableInertiaRotate` | Enable/disable inertia rotation |
| `EnableSelection` | Enable/disable object selection |
| `EnableSelectionMouseRButtonUp` | Enable right-click selection (default: True) |
| `FOV` | Field of View (45-74) |
| `InitialCameraBoundBox` | Initial camera position bounding box |
| `EnableInitialCamera` | Enable initial camera position |
| `BackgroundMode` | Background type |
| `BackgroundColorCount` | Background color count |
| `BackgroundColor1` | Background color 1 |
| `BackgroundColor2` | Background color 2 |
| `BackgroundColor3` | Background color 3 |
| `GradientPosition1` | Gradient position 1 |
| `GradientPosition2` | Gradient position 2 |
| `GradientPosition3` | Gradient position 3 |
| `GradientVectorX` | Linear gradient vector X |
| `GradientVectorY` | Linear gradient vector Y |
| `LightDirection` | Light direction (+X=left, -X=right, +Y=up, -Y=down, +Z=front, -Z=back) |
| `AmbientColor` | Ambient color |
| `DiffuseLightColor` | Diffuse light color |
| `Shininess` | Shininess (0-100) |
| `SpecularGamma` | Shader specular gamma (0-100) |
| `EdgeWidthRatio` | Edge width ratio (0-100) |
| `SilhouetteEdgeColor` | Silhouette edge color and transparency |
| `EnableHardwareAcceleration` | Enable hardware acceleration |
| `EnableDoubleClickFocusAndFit` | Enable double-click focus and fit |
| `EnableDoubleClick` | Enable/disable double click |
| `EnableParentSelection` | Enable parent selection on re-select |
| `Size` | 3D view area size |
| `ViewContainerHandle` | View container handle |
| `WireBoxRenderMode` | WireBox render mode during rotate/pan (default: False) |
| `WireBoxRenderModeLineWidth` | WireBox line width |
| `WireBoxRenderModeLineColor` | WireBox line color |
| `EnableBoxSelectionFrontObjectOnly` | Select only front-most object in box selection |
| `SelectSpatialPosition` | Selected 3D position |
| `SelectSpatialSpace` | Selected 3D space |
| `SelectNormalVector` | Selected normal vector |

### Methods

| Method | Description |
|--------|-------------|
| `SetSelectionObject3DType()` | Set XRay/Plastic/Transparent object selection type |
| `SetContextMenu(ViewContextMenuKind kind, ContextMenuStrip contextMenu)` | Set view context menu |
| `GetContextMenu(ViewContextMenuKind kind)` | Get view context menu |
| `EnableModelShaderEffect()` | Enable model shader |
| `EnableRenderShaderEffect()` | Enable render shader effect |
| `SetRenderMode(RenderModes mode)` | Set rendering mode |
| `GetRenderMode()` | Get rendering mode |
| `SetDefaultView(BoundBox3D box)` | Set initial camera position |
| `ResetView()` | Reset to initial view |
| `FitToView()` | Fit model to current view |
| `FitToView(Vertex3D pivot)` | Fit to view with rotation pivot |
| `FitToView(float margin, float screenMargin)` | Fit to view with margins |
| `FitToView(bool render, bool resetMouseState, float margin, float screenMargin)` | Fit to view with options |
| `MoveCenterToObject3d()` | Move center to object |
| `FlyToObject3d(float zoomRatio)` | Fly to selected object |
| `FlyToObject3d(List<Node> nodes, float zoomRatio)` | Fly to specified objects |
| `FlyToObject3d(List<(int,int)> entrys, float zoomRatio)` | Fly to specified entries |
| `BoxZoom()` | Box zoom (interactive) |
| `BoxZoom(Vector2 v1, Vector2 v2, TimeSpan timeSpan)` | Box zoom by screen coordinates |
| `BoxZoom(int x1, int y1, int x2, int y2, TimeSpan timeSpan)` | Box zoom by integer coordinates |
| `ZoomIn()` | Zoom in |
| `ZoomOut()` | Zoom out |
| `MoveCamera(CameraDirection camera)` | Move camera by direction |
| `MoveCamera(float x, float y, float z)` | Move camera to center position |
| `MoveCamera(Vertex3D point)` | Move camera to center on point |
| `MoveCamera(float x, float y, float z, float distance, bool resetView)` | Move camera to position with distance |
| `MoveCamera(Vertex3D point, float distance, bool resetView)` | Move camera to point with distance |
| `MoveCamera(Directions xAxis, Directions yAxis, Directions zAxis)` | Move camera ISO direction |
| `GetCameraData()` | Get current camera data |
| `SetCameraData(float[] matrix, float scale)` | Set camera data by matrix |
| `SetCameraData(CameraData camera)` | Set camera data |
| `SetCameraData(CameraData camera, TimeSpan timeSpan)` | Set camera data with animation |
| `GetCameraEyePosition()` | Get perspective camera eye position |
| `RotateCamera(ShipbuildingCameraDirection camera)` | Rotate camera (shipbuilding direction) |
| `RotateCamera(AxisDirection axis, float degree)` | Rotate camera by screen axis |
| `RotateCameraByAxis(Axis axis, Directions dir, float degree)` | Rotate camera by world axis |
| `RotateCameraByAxis(float degreeX, float degreeY, float degreeZ)` | Rotate camera by XYZ degrees |
| `RotateCameraByAxis(BaseAxis baseAxis, Axis axis, Directions dir, float degree)` | Rotate camera with base axis |
| `RotateCameraByScreenAxis(float degreeX, float degreeY, float degreeZ)` | Rotate camera by screen axis |
| `DegreesToRadians(float degree)` | Convert degrees to radians |
| `RadiansToDegrees(float radian)` | Convert radians to degrees |
| `CaptureImageToClipboard()` | Capture view to clipboard |
| `CaptureImageToClipboard(int x, int y, int width, int height)` | Capture region to clipboard |
| `CaptureImageToClipboard(Rectangle rectangle)` | Capture rectangle to clipboard |
| `CaptureImageToClipboard(Point start, Point end)` | Capture region to clipboard |
| `CaptureImage()` | Capture current view as Image |
| `CaptureImage(int x, int y, int width, int height)` | Capture region as Image |
| `CaptureImage(Rectangle rectangle)` | Capture rectangle as Image |
| `CaptureImage(Point start, Point end)` | Capture region as Image |
| `SetPivotPosition()` | Set pivot to last mouse position |
| `SetPivotPosition(int x, int y)` | Set pivot by screen coordinates |
| `SetPivotPosition(float x, float y, float z)` | Set pivot by 3D coordinates |
| `SetPivotPosition(Vertex3D pt)` | Set pivot by Vertex3D |
| `SetPivotPostionBySelectedNodeCenter()` | Set pivot to selected node center |
| `SetRotateCameraByPoint(float degreeX, float degreeY, float degreeZ, float x, float y, float z)` | Rotate around arbitrary point |
| `SetRotateCameraByPivot(float degreeX, float degreeY)` | Rotate around pivot |
| `SelectByScreenPosition(int screenX, int screenY, out float x, out float y, out float z)` | Select model by screen position |
| `BeginBackgroundRenderingMode(int width, int height)` | Begin offscreen rendering mode |
| `EndBackgroundRenderingMode()` | End offscreen rendering mode |
| `GetBackgroundRenderingImage()` | Get offscreen rendered image |
| `CommandOut()` | Cancel previous command |
| `Ghost()` | Ghost mode (temporarily make model transparent) |
| `Get2DProjectionVertex(int scale, bool vertexAll, int vertexHVDirNum, int imageWidth, int imageHeight, bool enableCoordinateCorrection)` | Extract model outline points |
| `ShowEdge(bool visible)` | Show/hide selected object edge info |
| `GetCameraViewAxis()` | Get camera direction |
| `GetCameraAxis()` | Get camera local axis directions (X=0, Y=1, Z=2) |
| `HitTest(int x, int y)` | Hit test at screen position (returns index, -1 if none) |
| `PointToViewClient(int x, int y)` | Convert screen point to view client coordinates |
| `PointToViewClient(Point point)` | Convert screen point to view client coordinates |
| `SetCameraPosAndDirection(bool useCameraDirection, Vector3D cameraDirection, Vector3D cameraUpVector, bool fitCameraByNodes, int[] index, float zoomRatio)` | Set camera position and direction for objects |
| `SetCameraRotateUpVector(Vector3D vector)` | Set camera fixed axis |
| `SetCameraRotateUpVector(float x, float y, float z)` | Set camera fixed axis by components |
| `GetImage(List<int> index, int width, int height)` | Get image of specified objects |
| `GetImage(int width, int height)` | Get image of selected objects |
| `WorldToScreen(float x, float y, float z)` | Convert 3D world to 2D screen coordinates |
| `WorldToScreen(Vertex3D world)` | Convert 3D world to 2D screen |
| `ScreenToWorld(float x, float y, float z)` | Convert 2D screen to 3D world coordinates |
| `ScreenToWorld(Vertex3D screen)` | Convert 2D screen to 3D world |
| `GetPickedSurfaceNormalVector(int x, int y)` | Get surface normal vector at picked point |
| `GetPickedSurfaceNormalVector(Point point)` | Get surface normal vector at picked point |
| `GetSurfaceNormalVector(Vertex3D v)` | Get surface normal at 3D position |
| `ShowObjectsSilhouetteEdge(List<Node> node, Color color)` | Set silhouette edge for objects |
| `ShowObjectsSilhouetteEdge(List<int> node, Color color)` | Set silhouette edge by index |
| `ClearObjectsSilhouetteEdge(List<Node> node)` | Clear silhouette edge for objects |
| `ClearObjectsSilhouetteEdge(List<int> node)` | Clear silhouette edge by index |
| `ClearObjectsSilhouetteEdge()` | Clear all silhouette edges |
| `SetMouseInputPreset(int preset)` | Set mouse input preset |
| `SetMouseInputPreset(MouseInputPreset preset)` | Set mouse input preset |
| `GetMouseInputPreset()` | Get current mouse input preset |
| `ShowExportTopViewImageDialog()` | [BETA] Show export top view image dialog |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind)` | Get objects from view area |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind)` | Get objects from screen rectangle |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | Get objects from view with internal filter |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | Get objects from screen rect with filter |
| `OnArrowKeyDown(Keys keyCode, bool ctrl, bool shift, bool alt, List<Node> node)` | Keyboard-based screen rotation |
| `SetCustomMouseWheel(int delta, int x, int y)` | Custom mouse wheel event |
| `SetCustomMouseDown(MouseButtons button, int x, int y)` | Custom mouse down event |
| `SetCustomMouseDoubleClick(MouseButtons button, int x, int y)` | Custom mouse double click event |
| `SetCustomMouseUp(MouseButtons button, int x, int y)` | Custom mouse up event |
| `SetCustomMouseMove(int x, int y)` | Custom mouse move event |
| `SetPerspectiveCamera(Vertex3D center, float distance, float height, float angle, float rotateModel)` | Set perspective camera |
| `SelectActiveView(int id)` | Select view (0-3) |
| `SetSubVeiw(int count)` | Create/delete sub-views |
| `GetSubViewCount()` | Get sub-view count |
| `GetNodeWithPosition(Point point)` | Get node and 3D position at screen point |
| `GetSelectSpatialPosition(bool isEdgeEndpointSnapEnabled, bool isEdgeMidpointSnapEnabled, bool isCircleCenterSnapEnabled, bool isPlanePointSnapEnabled)` | Select 3D position with snap options |
| `GetSelectSpatialSpace()` | Select 3D space |
| `SetBackgroundOneColor(Color color)` | Set single background color |
| `SetBackgroundTwoColor(List<Color> colors, List<float> gradientPosition, bool linear, List<float> vector)` | Set two-color gradient background |
| `SetBackgroundThreeColor(List<Color> colors, List<float> gradientPosition, bool linear, List<float> vector)` | Set three-color gradient background |

---

## Types NOT Found

The following types were searched for but do not exist in the XML documentation file:

- **ReviewManager** -- Not found
- **UserViewManager** -- Not found
