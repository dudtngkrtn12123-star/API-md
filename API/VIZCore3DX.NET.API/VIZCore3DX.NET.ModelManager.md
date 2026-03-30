## ModelManager (`VIZCore3DX.NET.Manager.ModelManager`)
Base: VIZCoreBase
VIZCore3DX.NET Model Manager. Provides functionality for opening, closing, adding, saving, exporting, and converting 3D model files in various formats (VIZX, VIZ, VIZXML, OBJ, STL, IDTF, U3D, VIZM, VIZW). Also supports stream-based loading, CAD conversion, simplified model export, markup JSON import/export, model matrix, and attribute management.

### Nested Types

#### Enum: FileVersion
VIZX File Version.

| Value | Description |
|---|---|
| `V203` | VIZ V.203 |
| `V204` | VIZ V.204 |
| `V208` | VIZ V.208 |
| `V303` | VIZ V.303 |
| `V304` | VIZ V.304 |

#### Enum: SimplifiedUnit
Simplified Mesh Unit.

| Value | Description |
|---|---|
| `TRIANGLE_MESH` | Triangle Mesh |
| `TRIANGLE_SET_MESH` | Triangle Set Mesh |

#### Enum: ExcludeHiddenObjects
Exclude Hidden Objects.

| Value | Description |
|---|---|
| `NONE` | None |
| `EXPORT_HIDDEN` | Export excluded hidden objects as hidden |
| `EXPORT_VISIBLE` | Export excluded hidden objects as visible |

### Events

| Event | Description |
|---|---|
| `OnModelOpenedEvent` | Model opened event |
| `OnModelClosedEvent` | Model closed event |
| `OnModelProgressChangedEvent` | Model load progress changed event |
| `OnStreamProgressChangedEvent` | Stream progress changed event handler |

### Fields

| Field | Description |
|---|---|
| `_StreamStatus` | Begin Stream ~ End Stream status management |

### Properties

| Property | Type | Description |
|---|---|---|
| `OpenFilter` | | Open filter |
| `AddFilter` | | Add filter |
| `SaveFilterVIZX` | | VIZX file save filter |
| `SaveFilterVIZXML` | | VIZXML file save filter |
| `SaveFilter` | | VIZX file save filter |
| `ExportFilter` | | Export filter |
| `EnableBody` | `bool` | Whether to use Body nodes |
| `Security` | | Model security management |
| `SpaceSearch` | | Space search |
| `Models` | | Model data |
| `Count` | | Number of currently loaded model files |
| `Files` | | List of currently loaded model files (path + file name) |
| `OpenMergeStructureMode` | | Node merge option when opening a model. Must be set before opening, and restored after opening. |
| `SaveMergeStructureMode` | | Node merge option when saving a model. Must be set before saving, and restored after saving. |
| `GenerateEdgeData` | `bool` | Whether to generate edge data when opening a model. Must be set before opening. |
| `EnableUndoRedo` | `bool` | Enable/disable Undo/Redo. Default: False |
| `UncheckToUnload` | `bool` | Auto-unload model |
| `ReadNormalCylinderSide` | | Normal cylinder quality count. Range: 12~36. Default: 12 |
| `ReadSmallCylinderSide` | | Small cylinder quality count. Range: 6~36. Default: 6 |
| `MeshCount` | | Mesh count of loaded geometry. Returns -1 if no model is loaded or not initialized |
| `BoundBox` | `BoundBox3D` | Returns the overall bounding box of the model |
| `ModelNodeStatus` | | Model node information |
| `ModelDataChanged` | `bool` | Whether model data has been changed |
| `DgnQuality` | | DGN Quality. 0 (Default). Range: 0~8 |
| `AllowDuplicateModel` | `bool` | Whether to allow duplicate models |
| `PrimitiveDataReadWrite` | | Primitive data read/write option |
| `BodyToPart` | `bool` | Body to Part conversion option: creates a Part node above Body nodes for CAD data modeled only as Body. Default: False |
| `RemoveNodeNameSlashOption` | `bool` | Option to remove leading slash ('/') from CAD file node names. Default: False |
| `FileSetStatus` | | Model file-set status |
| `KeyAttributeName` | `string` | Key attribute name. Included in snapshot export/import state and markup (note, measurement, section, snapshot, grid system) export/import state |

### Methods

| Method | Returns | Description |
|---|---|---|
| `NewEmptyModel(string name)` | `int` | Create an empty model. Returns the created node index |
| `Contains(string name, CompareOption option)` | `bool` | Check for duplicate model files |
| `List_Add(string val)` | `void` | Add to list |
| `List_AddRange(List<string> list)` | `void` | Add range to list |
| `ModelCheck(string val)` | `bool` | Check if model can be opened/added |
| `Close()` | `void` | Close model |
| `RemoveDeletedItem(List<Node> items)` | `void` | Remove deleted file nodes from Models collection |
| `IsOpen()` | `bool` | Check if a model is open. Returns True if open, False otherwise |
| `IsOpen(string file)` | `bool` | Check if a specific model file is open |
| `IsOpenByName(string name, CompareOption option)` | `bool` | Check if a model is open by name |
| `IsAllowFileFormat(string file, bool alert)` | `bool` | Check if file format is supported |
| `Open(string file)` | `bool` | Open model from file path |
| `OpenUri(string uri)` | `bool` | Open model from URI |
| `OpenUri(string name, string uri)` | `bool` | Open model from URI with model name |
| `OpenStream(StreamData stream)` | `bool` | Open stream data object |
| `OpenStream(string name, byte[] buffer)` | `bool` | Open model from stream data |
| `OpenFileDialog()` | `bool` | Show open model dialog |
| `LoadNodeDefaultProperties()` | `void` | Load node properties (original color, surface area, volume, COG, user-defined attributes) |
| `Add(List<string> files)` | `bool` | Add models from file list |
| `Add(List<string> files, bool updateData)` | `bool` | Add models with data update option |
| `Add(List<string> files, out Dictionary<string, Node> addedNodes)` | `bool` | Add models and return added nodes |
| `Add(List<string> files, out Dictionary<string, Node> addedNodes, bool updateData)` | `bool` | Add models with added nodes and data update option |
| `Add(string[] files)` | `bool` | Add models from file array |
| `Add(string[] files, bool updateData)` | `bool` | Add models from file array with data update option |
| `Add(string[] files, out Dictionary<string, Node> addedNodes)` | `bool` | Add models from file array and return added nodes |
| `Add(string[] files, out Dictionary<string, Node> addedNodes, bool updateData)` | `bool` | Add models from file array with added nodes and data update option |
| `AddStream(List<StreamData> items)` | `bool` | Add stream data collection |
| `AddStream(List<StreamData> items, bool updateData)` | `bool` | Add stream data collection with data update option |
| `AddStream(List<StreamData> items, out Dictionary<string, Node> addedNodes, bool updateData)` | `bool` | Add stream data collection with added nodes and data update option |
| `BeginStream()` | `void` | Begin stream loading |
| `AddStream(StreamData stream)` | `void` | Add single stream data item |
| `EndStream()` | `void` | End stream loading |
| `AddStreamFileDialog()` | `bool` | Show add stream file dialog |
| `AddFileDialog()` | `bool` | Show add model file dialog |
| `Append(List<string> files)` | `bool` | Append models from file list |
| `Append(List<string> files, bool updateData)` | `bool` | Append models with data update option |
| `Append(List<string> files, out Dictionary<string, Node> appendedNodes, bool updateData)` | `bool` | Append models with appended nodes and data update option |
| `Append(string[] files)` | `bool` | Append models from file array |
| `Append(string[] files, bool updateData)` | `bool` | Append models from file array with data update option |
| `Append(string[] files, out Dictionary<string, Node> appendedNodes, bool updateData)` | `bool` | Append models from file array with appended nodes and data update option |
| `AppendStream(List<StreamData> stream)` | `bool` | Append stream data |
| `AppendStream(List<StreamData> stream, bool updateData)` | `bool` | Append stream data with data update option |
| `AppendStream(List<StreamData> stream, out Dictionary<string, Node> appendedNodes, bool updateData)` | `bool` | Append stream data with appended nodes and data update option |
| `AppendFileDialog()` | `bool` | Show append file dialog |
| `SaveVIZX(string file)` | `bool` | Save model in VIZX format |
| `SaveVIZXML(string file)` | `bool` | Save model in VIZXML format |
| `SaveAsVIZX(string file)` | `bool` | Save model as VIZ format |
| `SaveAsVIZXML(string file)` | `bool` | Save model as VIZXML format |
| `Save(SaveFileType type, string file, bool saveAs)` | `bool` | Save model with file type, name, and save-as option |
| `SaveFileDialog()` | `bool` | Show save model dialog |
| `SaveAsFileDialog()` | `bool` | Show save-as model dialog |
| `SaveDuplicate(SaveFileType type, string file, bool saveAs)` | `bool` | Save model containing duplicate models |
| `ExportModelDialog()` | `void` | Show export model dialog |
| `ExportStructureDialog()` | `void` | Show export structure dialog |
| `ExportStructure(string, bool, bool, bool, bool)` | `void` | Export structure |
| `ExportOutsideDialog(List<Node> nodes)` | `string` | Show export outside dialog. Returns file path |
| `ExportNode(int index, string path)` | `bool` | Export node by index to path |
| `ExportNodeDialog(int index)` | `bool` | Show export node dialog by index |
| `ExportNodeDialog(Node node)` | `bool` | Show export node dialog by node |
| `ExportNodesDialog(List<Node> nodes)` | `bool` | Show export specified nodes dialog |
| `ExportNodes()` | `bool` | Export selected nodes |
| `ExportNodes(string path)` | `bool` | Export selected nodes to path |
| `ExportNodes(string path, List<Node> nodes)` | `bool` | Export specified nodes to path |
| `ExportVIZX(string file)` | `bool` | Export to VIZX file format |
| `ExportVIZX(string file, List<Node> node)` | `bool` | Export specified nodes to VIZX file format |
| `ExportVIZ(string file, ModelExportFilter filter)` | `bool` | Export filtered objects to VIZ file format |
| `ExportVIZ(string file, List<int> index)` | `bool` | Export specified objects to VIZ file format by index |
| `ExportVIZXML(string file)` | `bool` | Export to VIZXML file format |
| `ExportVIZM(string file)` | `bool` | Export to VIZM (Mobile) file format |
| `ExportVIZW(string file)` | `bool` | Export to VIZW (Web) file format |
| `MergeSingleNode(string input, string output)` | `bool` | Merge model into a single node |
| `ExportObjDialog()` | `bool` | Show export OBJ dialog |
| `ExportObj(string file)` | `bool` | Export to OBJ file format |
| `ExportObj(string file, ModelExportFilter filter)` | `bool` | Export filtered objects to OBJ file format |
| `ExportObj(string file, List<int> index)` | `bool` | Export specified objects to OBJ file format by index |
| `ExportObj(string file, List<Node> node)` | `bool` | Export specified nodes to OBJ file format |
| `ExportSTL(string file, ExportStlFileType type)` | `bool` | Export to STL (ASCII/Binary) file format |
| `ExportSTL(string file, ExportStlFileType type, ModelExportFilter filter)` | `bool` | Export filtered objects to STL file format |
| `ExportSTL(string file, ExportStlFileType type, List<int> index)` | `bool` | Export specified objects to STL file format by index |
| `ExportIdtf(string file)` | `bool` | Export to IDTF file format |
| `ExportIdtf(string file, ModelExportFilter filter)` | `bool` | Export filtered objects to IDTF file format |
| `ExportIdtf(string file, List<int> index)` | `bool` | Export specified objects to IDTF file format by index |
| `ExportIdtf(string file, List<Node> node)` | `bool` | Export specified nodes to IDTF file format |
| `ExportU3D(string file)` | `bool` | Export to U3D file format |
| `ExportU3D(string file, ModelExportFilter filter)` | `bool` | Export filtered objects to U3D file format |
| `ExportU3D(string file, List<int> index)` | `bool` | Export specified objects to U3D file format by index |
| `ExportU3D(string file, List<Node> node)` | `bool` | Export specified nodes to U3D file format |
| `ExportFileDialog(bool showFileInExplorer)` | `bool` | Show export file dialog with explorer option |
| `GetModelInformation()` | `ModelInformation` | Get detailed information of the currently loaded model |
| `ConvertToVIZ(string input, string output, bool edge, FileVersion ver, bool showFileInExplorer)` | `bool` | Convert CAD file to VIZ format. If an ATT file with the same name exists, attributes are included |
| `MergeToVIZ(List<string> input, string output, FileVersion ver, bool showFileInExplorer)` | `bool` | Merge multiple VIZ files into a single VIZ file |
| `ConvertToVIZWithAttribute(string input, string output, List<string> includeKey, List<string> excludeKey, string attributePath, bool showFileInExplorer)` | `bool` | Convert CAD file to VIZ format including attribute information from multiple attribute files |
| `ConvertFileDialog(bool showFileInExplorer)` | `bool` | Show CAD to VIZ conversion dialog |
| `ConvertToVIZ(string input, string mergeFilter, string output, bool showFileInExplorer)` | `bool` | Convert CAD file to VIZ format with shape merge conditions |
| `ExportSimplifiedModel(string input, string output, bool keepStructure, SimplifiedUnit unit, bool showFileInExplorer)` | `bool` | Export simplified (lightweight) model from CAD/VIZ file |
| `ExportSimplifiedModel(string input, string output, bool keepStructure, bool limitBoundBox, float minX, float minY, float minZ, float maxX, float maxY, float maxZ, bool limitMesh, int meshCount, SimplifiedUnit unit, bool showFileInExplorer)` | `bool` | Export simplified model with bounding box and mesh count limits |
| `ExportSimplifiedModel(string input, string output, bool keepStructure, bool limitBoundBox, float minX, float minY, float minZ, float maxX, float maxY, float maxZ, bool limitMesh, int meshCount, SimplifiedUnit unit, bool qualityLow, bool showFileInExplorer)` | `bool` | Export simplified model with quality option |
| `ExportSimplifiedModel(string input, string output, bool keepStructure, bool limitBoundBox, float minX, float minY, float minZ, float maxX, float maxY, float maxZ, bool limitMesh, int meshCount, SimplifiedUnit unit, int virtualScreenSize, int virtualScreenCount, bool showFileInExplorer)` | `bool` | Export simplified model with virtual screen settings |
| `ExportSimplifiedModel(string output, bool keepStructure, SimplifiedUnit unit, int virtualScreenSize, int virtualScreenCount, ExcludeHiddenObjects excludeHiddenObjects, bool showFileInExplorer)` | `bool` | Export simplified model of current model with hidden object exclusion |
| `ExportSimplifiedModel(string output, bool keepStructure, bool limitBoundBox, float minX, float minY, float minZ, float maxX, float maxY, float maxZ, bool limitMesh, int meshCount, SimplifiedUnit unit, int virtualScreenSize, int virtualScreenCount, ExcludeHiddenObjects excludeHiddenObjects, bool showFileInExplorer)` | `bool` | Export simplified model of current model with all options |
| `ExportVIZM(string input, string output, bool showFileInExplorer)` | `bool` | Convert VIZ to VIZM |
| `ExportVIZW(string input, string output, bool showFileInExplorer)` | `bool` | Convert VIZ to VIZW |
| `ConvertToVIZW(string input, string output, bool viz, int triangleMeshCount, LogKind log, bool remainsaveviz)` | `bool` | Convert to VIZWide3D model (*.VIZW) with detailed options |
| `ConvertToVIZW(string input, string output)` | `bool` | Convert to VIZWide3D model (*.VIZW) |
| `ConvertToVIZW(string input)` | `bool` | Convert to VIZWide3D model (*.VIZW) using same path |
| `ClearAttribute(string input, string output, bool showFileInExplorer)` | `bool` | Remove attribute information from lightweight 3D file (VIZX) |
| `ExportAttribute(string input, string output, bool showFileInExplorer)` | `bool` | Export attribute information from VIZX file as metadata |
| `SetModelDataChanged()` | `void` | Set model data changed flag |
| `SetDgnDeviationDialog()` | `void` | Show DGN deviation setting dialog |
| `SetMergeNodeRuleFile(string file)` | `void` | Set XML rule file for node merging during CAD model open/add |
| `ClearMergeNodeRuleFile()` | `void` | Clear XML rule file for node merging |
| `SetModelMatrix(float[] matrix)` | `void` | Set model matrix (4x4) |
| `FireProgressEvent(ModelProgressModes mode, int progress)` | `void` | Set progress event |
| `ExportMarkupJson(string path, bool includeNotes, bool includeMeasures, bool includeSections, bool includeSnapshots, bool includeGridSystem)` | `bool` | Export markup (notes, measurements, sections, snapshots, grid system) as JSON |
| `ExportMarkupJsonDialog(bool includeNotes, bool includeMeasures, bool includeSections, bool includeSnapshots, bool includeGridSystem)` | `bool` | Show export markup JSON dialog |
| `ImportMarkupJson(string path, bool includeNotes, bool includeMeasures, bool includeSections, bool includeSnapshots, bool includeGridSystem)` | `bool` | Import markup (notes, measurements, sections, snapshots, grid system) from JSON |
| `ImportMarkupJsonDialog(bool includeNotes, bool includeMeasures, bool includeSections, bool includeSnapshots, bool includeGridSystem)` | `bool` | Show import markup JSON dialog |
| `GetModelBoundBox(string path)` | `BoundBox3D` | Returns the bounding box of a VIZX file (static) |
| `GetModelThumbnail(string path)` | `Image` | Returns the thumbnail image from a VIZ file header (static) |
| `GetModelNodeThumbnail(string path, CameraDirection dir, int width, int height)` | `Dictionary<int, Image>` | Generate and return thumbnail images per node from a VIZ file |
| `GetModelThumbnail(string path, CameraDirection dir, int width, int height)` | `Image` | Generate and return a thumbnail image from a VIZ file |
| `GetModelStructure(string path, bool includeBody)` | | Returns the structure of a VIZ file |
