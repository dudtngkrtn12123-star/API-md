## Object3DManager (`VIZCore3DX.NET.Manager.Object3DManager`)
Base: VIZCoreBase
Object3D Manager. Provides functionality for showing/hiding, selecting, querying, deleting, renaming, copying, and manipulating 3D objects. Includes sub-managers for color, transform, geometry properties, UDA (User Defined Attributes), find, locked hidden/select, groups, disassembly, material, and primitives.

### Nested Types

#### Enum: NodeEventKind
Node event type.

| Value | Description |
|---|---|
| `CREATE_NODE` | Node created |
| `DELETED_NDOE` | Node deleted |
| `SHOW_CHANGED_NODE` | Node show/hide changed |
| `SELECTION_CHANGED_NODE` | Node selection changed |
| `COLOR_CHANGED_NODE` | Node color changed |
| `ALPHA_CHANGED_NODE` | Node transparency changed |
| `TRANSFORMED_NODE` | Node moved/transformed |

### Events

| Event | Description |
|---|---|
| `OnObject3DVisibleChangedEvent` | Object show/hide status changed event |
| `OnNodeEvent` | Object node event (creation, deletion, show, selection, color, alpha, transform changes) |

### Properties

| Property | Type | Description |
|---|---|---|
| `Color` | | Object color and transparency management |
| `Transform` | | Object move and rotation management |
| `GeometryProperty` | | Geometry property management |
| `UDA` | | UDA (User Defined Attribute) / property management |
| `Find` | | Search management |
| `LockedHidden` | | Object locked-hidden management |
| `LockedSelect` | | Object locked-select management |
| `Group` | | Object group management |
| `Disassembly` | | Object disassembly management |
| `Material` | | Material management |
| `Primitive` | | Primitive management |
| `AllowDeleteObjects` | `bool` | Whether objects can be deleted. Default: True |

### Methods

| Method | Returns | Description |
|---|---|---|
| `Show(Object3DKind kind, bool visible)` | `void` | Show/hide objects by object kind |
| `Show(List<Node> nodes, bool visible)` | `void` | Show/hide objects by node list |
| `Show(Node node, bool visible)` | `void` | Show/hide a single object by node |
| `Show(string keyword, bool visible, bool fullMatch)` | `void` | Show/hide objects by keyword |
| `ShowVIZXMLRoot()` | `void` | Show VIZXML top-level node |
| `GetRootNodes()` | `List<Node>` | Return root nodes |
| `HasSelectedObjects()` | `bool` | Return whether any objects are selected |
| `GetSelectedObjectVisibleStatus()` | | Return show/hide status of selected objects |
| `Select(Object3dSelectionModes mode)` | `void` | Select objects by selection mode (SELECT_ALL, INVERT_SELECTION, DESELECT_ALL) |
| `Select(Node node, bool selection, bool pivot)` | `void` | Select/deselect a node with rotation pivot option |
| `Select(List<Node> nodes, bool selection, bool pivot)` | `void` | Select/deselect nodes with rotation pivot option |
| `SelectByScreenPosition(int x, int y, bool append)` | `int` | Select object by screen X, Y coordinates. Returns selected object index (-1 if none) |
| `Select(int x1, int y1, int x2, int y2, bool fullContainsOnly)` | `void` | Select objects within screen coordinate rectangle |
| `SelectByBox(Object3DSelectionBoxModes mode)` | `void` | Selection box (0: cancel, 1: single, 2: multiple) |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind)` | `List<Node>` | Return objects in view screen area |
| `FromScreen(int x, int y)` | | Return objects at screen coordinate |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind)` | `List<Node>` | Return objects in screen coordinate rectangle |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | `List<Node>` | Return objects in view area with internal objects filter |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | `List<Node>` | Return objects in screen rectangle with internal objects filter |
| `HitTest(int x, int y)` | `int` | Hit test at screen coordinates. Returns object index (-1 if none) |
| `FromBox(BoundBox3D box, BoundBox3D.BoxRelation relation, bool isBodyOnly)` | `List<Node>` | Return objects within bounding box |
| `FromFilter(Object3dFilter filter)` | `List<Node>` | Get objects by filter (ROOT, FILE, ALL, LEAF_ASSEMBLY, PART, VISIBLE_PART, HIDDEN_NODE, SELECTED_ALL, etc.) |
| `FromDepth(int depth)` | `List<Node>` | Get objects by depth |
| `GetNodeNameMapFromDepth(int depth)` | `Dictionary<string, List<Node>>` | Return node name map at specified depth |
| `GetNodeFromDepthAmongParts(int depth, List<Node> nodes)` | `List<Node>` | Return nodes at specified depth from node list |
| `GetNodeNameMap(Object3dFilter filter)` | `Dictionary<string, List<Node>>` | Return node name map by filter |
| `GetNodes(string name, bool fullMatch, bool assemblyOnly)` | `Dictionary<string, List<Node>>` | Find nodes by name with match and type options |
| `GetNodes(string name)` | `List<Node>` | Return nodes matching name |
| `GetNodes(int entityId, int index)` | `List<Node>` | Get node by entityId and index |
| `GetNodes(List<(int, int)> entrys)` | `List<Node>` | Get node list by entry list |
| `GetNodes(string name, List<string> subNames, uint? depth, uint? subDepth, bool? isVisible, bool assemblyOnly)` | `List<Node>` | Get nodes by name and subnames with optional filters |
| `GetNodePathMap()` | `Dictionary<string, Node>` | Return node path map |
| `GetNodeNameMap()` | `Dictionary<string, Node>` | Return node name map (excludes duplicates) |
| `GetNodesFromUDAKey(string key, uint? depth, bool isKeyDefined, bool isVisible, bool assemblyOnly)` | `List<Node>` | Get nodes by UDA key with optional filters |
| `FromEntry(int entityID, int index)` | `Node` | Get object by entity ID and index |
| `GetSelectedIndexInSelectedOrder()` | `List<int>` | Return selected object indices in selection order |
| `GetSelectedNodeInSelectedOrder()` | `List<Node>` | Return selected objects in selection order |
| `GetChildObject3d(Node node, Object3DChildOption option)` | `List<Node>` | Get child objects (CHILD_ONLY or ALL_CHILDREN) |
| `GetChildObject3d(int entityID, int index, NodeFilterKind filter)` | `List<Node>` | Get child nodes by entity ID and filter |
| `GetNodePath(int entityID, int index)` | `string` | Return node path |
| `GetNodeStructure(int index, bool topdown)` | `string` | Return node structure path (Top-Down or Bottom-Up) |
| `GetParentNode(Node node)` | `Node` | Return parent node |
| `GetMeshCount(int index, bool ignoreNodeKind)` | `int` | Return mesh count for a node |
| `FromZone(float minX, float minY, float minZ, float maxX, float maxY, float maxZ, BoundBoxSearchOption option, bool visibleOnly, bool partType)` | `List<Node>` | Return objects within zone by coordinates |
| `FromZone(Vertex3D min, Vertex3D max, BoundBoxSearchOption option, bool visibleOnly, bool partType)` | `List<Node>` | Return objects within zone by vertices |
| `FromZone(BoundBox3D boundBox, BoundBoxSearchOption option, bool visibleOnly, bool partType)` | `List<Node>` | Return objects within zone by bounding box |
| `ShowSearchForSpaceDialog()` | `void` | Show search for space dialog |
| `DeleteSelectedObject3D(bool alert)` | `void` | Delete selected objects with optional confirmation |
| `Delete(List<Node> nodes)` | `void` | Delete objects by node list |
| `Rename(int index, string name)` | `void` | Rename object by index |
| `Rename(int index, string name, bool rebuildTree)` | `void` | Rename object by index with tree refresh option |
| `ReplaceName(string oldValue, string newValue)` | `void` | Replace node names |
| `RemoveNodeWithoutBody()` | `void` | Remove nodes without Body nodes |
| `RemoveBodyWithoutShape()` | `void` | Remove Body nodes without shapes |
| `RemoveObjectsWithDuplicateNames()` | `void` | Remove objects with duplicate names (under same parent) |
| `CopyNodeNameToClipboard()` | `void` | Copy selected object's node name to clipboard |
| `GetEdgeVertex(int index, bool removeDuplicate)` | `List<Object3DEdgeVertex>` | Return edge vertex information for an object |
| `GetOsnapPoint(int index)` | | Return Osnap point information |
| `GetSurfaceVertexClosestToModelCenter()` | `Vertex3D` | Return surface vertex closest to model center for selected objects |
| `GetSurfaceVertexClosestToModelCenter(List<int> index)` | `Vertex3D` | Return surface vertex closest to model center for specified indices |
| `GetSurfaceVertexClosestToModelCenter(List<Node> node)` | `Vertex3D` | Return surface vertex closest to model center for specified nodes |
| `DuplicateNode(bool alert)` | `void` | Duplicate selected nodes with optional confirmation |
| `CopyNodes(bool alert)` | `Dictionary<int, int>` | Copy selected nodes. Returns KEY: selected node index, VALUE: new node index |
| `CopyNodes(List<Node> node, bool alert)` | `Dictionary<int, int>` | Copy specified nodes. Returns KEY: source node index, VALUE: new node index |
| `CopyNodes(List<int> index, bool alert)` | `Dictionary<int, int>` | Copy specified nodes by index |
| `GetNodeKind(int entityID, int index)` | `NodeKind` | Return node type (Assembly, Part, Body) by index |
| `IsChildObject3d(int entityID, int parentIndex, int nodeIndex)` | `bool` | Check if node is a child of the specified parent |
| `GetNodeCount()` | `int` | Return total node count (Assembly + Part + Body) |
| `GetPartialNode(bool assembly, bool part, bool body)` | `List<Node>` | Return nodes with partial information (index, name, type) for fast performance |
| `FillNodeData(List<Node> items)` | `List<Node>` | Fill additional data for nodes returned by GetPartialNode |
| `GetBodyCount(int entityID, int index)` | `int` | Get body count for a node |
| `ShowPrimitiveDialog(Primitives primitive, Node selectedNode, int sideCount)` | `void` | Show primitive creation dialog |
| `GetAssemblyBrowserControl(bool includePart)` | `AssemblyBrowserControl` | Get assembly browser control |
| `GetAssemblyBrowserControl(Node selectedNode, bool includePart)` | `AssemblyBrowserControl` | Get assembly browser control with selected node |
| `ShowAssemblyBrowserDialog()` | `Node` | Show assembly browser dialog. Returns selected node |
| `ShowAssemblyBrowserDialog(Node selectedNode)` | `Node` | Show assembly browser dialog with pre-selected node |
| `LockObjects(string keyword, bool fullMatch, bool status)` | `void` | Lock and hide objects by keyword |
| `GetBoundBox(List<Node> nodes)` | `BoundBox3D` | Return bounding box for specified nodes |
| `GetBoundBox(List<Node> nodes, bool visibleOnly)` | `BoundBox3D` | Return bounding box for specified nodes (visible only option) |
| `GetCenter(List<Node> nodes, bool visibleOnly)` | `Vertex3D` | Return center point for specified nodes |
| `MergeAssembly(List<int> index, bool loadEdge)` | `bool` | Merge assembly children into single node by index |
| `MergeAssembly(List<Node> node, bool loadEdge)` | `bool` | Merge assembly children into single node by nodes |
| `MergeAssembly(bool loadEdge)` | `bool` | Merge selected assembly children into single node |
| `SplitObjects(List<Node> nodes, int sectionId, bool selectedOnly)` | `bool` | Split (cut) model by section |
| `SplitObjects(int sectionId, bool selectedOnly)` | `bool` | Split (cut) model by section ID |
| `SplitObjects(string path, int sectionId)` | `bool` | Split (cut) model and save to path |
