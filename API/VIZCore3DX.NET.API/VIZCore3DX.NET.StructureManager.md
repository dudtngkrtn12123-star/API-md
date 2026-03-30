## StructureManager (`VIZCore3DX.NET.Manager.StructureManager`)
Base: VIZCoreBase
Structure manager. Provides functionality for creating, moving, copying, renaming, and linking nodes and bodies within the model structure hierarchy.

### Methods

| Method | Returns | Description |
|---|---|---|
| `RebuildData()` | `void` | Rebuild generated data |
| `MoveNodeToNode(int sourceNodeIndex, int destNodeIndex)` | `void` | Move a node to a new parent node |
| `MoveNodes(List<int> id, List<int> parentId, List<NodeKind> kind)` | `void` | Move nodes (by ID, parent ID, and node kind) |
| `MoveNodes(List<int> id, List<int> parentId, List<NodeKind> kind, bool rebuildData)` | `void` | Move nodes with optional data rebuild |
| `MoveNodes(List<int> id, List<int> parentId, List<int> kind)` | `void` | Move nodes (by ID, parent ID, and kind as int) |
| `MoveNodes(List<int> id, List<int> parentId, List<int> kind, bool rebuildData)` | `void` | Move nodes with optional data rebuild (kind as int) |
| `MoveNodes(List<int> index, List<NodeKind> kind, int parentIndex)` | `void` | Move nodes to a new parent by index |
| `MoveNodes(List<int> index, List<NodeKind> kind, int parentIndex, bool rebuildData)` | `void` | Move nodes to a new parent by index with optional data rebuild |
| `MoveNodes(List<int> index, List<int> kind, int parentIndex)` | `void` | Move nodes to a new parent by index (kind as int) |
| `MoveNodes(List<int> index, List<int> kind, int parentIndex, bool rebuildData)` | `void` | Move nodes to a new parent by index with optional data rebuild (kind as int) |
| `MoveNodes(List<Node> source, Node target)` | `void` | Move source nodes to a target parent node |
| `MoveNodes(List<Node> source, Node target, bool rebuildData)` | `void` | Move source nodes to a target parent node with optional data rebuild |
| `MoveNodes(List<Node> source, int targetIndex)` | `void` | Move source nodes to a target parent node index |
| `MoveNodes(List<Node> source, int targetIndex, bool rebuildData)` | `void` | Move source nodes to a target parent node index with optional data rebuild |
| `CopyNodes(List<Node> node)` | `Dictionary<int, int>` | Copy specified nodes. Returns dictionary mapping source to new node index |
| `CopyNodes(List<int> index)` | `Dictionary<int, int>` | Copy specified nodes by index |
| `CopyNodes()` | `Dictionary<int, int>` | Copy selected nodes. Returns dictionary mapping selected to new node index |
| `MoveBodyToNode(int sourceNodeIndex, int destNodeIndex)` | `void` | Move a body to a new parent node |
| `DuplicateNode(bool alert)` | `void` | Duplicate selected nodes. Set alert to show user confirmation message |
| `Rename(int index, string name)` | `void` | Rename a node |
| `Rename(int index, string name, bool rebuildTree)` | `void` | Rename a node with optional tree refresh |
| `CreateNode(int parentNodeIndex, NodeKind kind, string name)` | `Node` | Create a node under the specified parent |
| `CreateNode(int parentNodeIndex, string name, string file)` | `Node` | Create a node linked to a VIZ file |
| `CreateNode(int parentNodeIndex, string name, string file, string node)` | `Node` | Create a node linked to a VIZ file and node path |
| `CreateBody(int parentNodeIndex, string name)` | `int` | Create a body node. Returns body node ID |
| `CreateBody(int parentNodeIndex, string name, out int bodyIndex)` | `int` | Create a body node. Returns body ID and outputs body node index |
| `GetMaxId()` | `int` | Get the maximum available node ID in the current model |
| `CreateNodes(List<int> id, List<int> parentId, List<NodeKind> kind, List<string> name)` | `void` | Create multiple nodes at once |
| `CreateNodes(List<NewNodeItem> items)` | `void` | Create multiple nodes from a list of NewNodeItem |
| `CreateNodes(List<NewNodeItem> items, bool rebuildData)` | `void` | Create multiple nodes with optional data rebuild |
| `LinkExternalFile(int nodeIndex)` | `Node` | Link a VIZ file to a node (dialog) |
| `LinkExternalFile(int nodeIndex, string file)` | `Node` | Link a specified VIZ file to a node |
| `LinkExternalFile(int nodeIndex, string file, bool rebuildData)` | `Node` | Link a VIZ file to a node with optional data rebuild |
| `LinkExternalNode(int nodeIndex, string file, string nodePath)` | `Node` | Link a VIZ file node path to a node |
| `LinkExternalNode(int nodeIndex, string file, string nodePath, bool rebuildData)` | `Node` | Link a VIZ file node path to a node with optional data rebuild |
| `LinkExternalNode(int nodeIndex)` | `Node` | Link a VIZ file's node to a node (dialog) |
