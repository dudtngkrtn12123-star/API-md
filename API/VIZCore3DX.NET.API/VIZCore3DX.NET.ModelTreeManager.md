## ModelTreeManager (`VIZCore3DX.NET.Manager.ModelTreeManager`)
Base: VIZCoreBase
ModelTree Manager

### Properties
- `IntPtr Handle { get }` -- ModelTree handle
- `IntPtr Handler { get }` -- ModelTree handler
- `Boolean HorizontalScroll { get/set }` -- ModelTree horizontal scroll
- `Boolean VerticalScroll { get/set }` -- ModelTree vertical scroll
- `Boolean Developer { get/set }` -- Developer mode. Changes tree text to: NodeIndex (NodeID) - NodeName

### Fields
- `ContextMenuStrip ContextMenu` -- ModelTree context menu

### Events
- `ModelTreeContextMenuOpeningEventHandler OnModelTreeContextMenuOpeningEvent` -- Model tree context menu opening event
- `ModelTreeMouseDownEventHandler OnModelTreeMouseDownEvent` -- Model tree mouse down event
- `ModelTreeMouseUpEventHandler OnModelTreeMouseUpEvent` -- Model tree mouse up event
- `ModelTreeNodeVisibleChangedEventHandler OnModelTreeNodeVisibleChangedEvent` -- Model tree node visible changed event

### Methods
- `Void SetContextMenu(ModelTreeContextMenuKind kind, ContextMenuStrip contextMenu)` -- Set model tree context menu
- `ContextMenuStrip GetContextMenu(ModelTreeContextMenuKind kind)` -- Get model tree context menu
- `Void Expand(Node node)` -- Expand model tree node (top-down)
- `Void Collapse(Node node)` -- Collapse model tree node
- `Void Lock(List<Node> items)` -- Lock model tree nodes
- `Void Lock(List<Int32> index)` -- Lock model tree nodes by index
- `Void Unlock(List<Node> items)` -- Unlock model tree nodes
- `Void Unlock(List<Int32> index)` -- Unlock model tree nodes by index
- `Void Focus(Node item)` -- Focus on a model tree node
- `Void Focus(Int32 index)` -- Focus on a model tree node by index
- `Node FormByMousePoistion()` -- Get node at current mouse position in model tree
- `Void Refresh()` -- Refresh model tree control
- `Void Rebuild()` -- Rebuild model tree
