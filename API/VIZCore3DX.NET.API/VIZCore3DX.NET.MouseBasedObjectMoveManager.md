## MouseBasedObjectMoveManager (`VIZCore3DX.NET.Manager.MouseBasedObjectMoveManager`)
Base: VIZCoreBase
A class that manages moving objects with the mouse

### Nested Types

#### MovingOptions (Enum)
- `MOVE` -- Move
- `ROTATION` -- Rotation

### Events
- `MouseBaseObjectMoveEventHandler OnMouseDownEvent` -- Mouse down event
- `MouseBaseObjectMoveEventHandler OnMouseMoveEvent` -- Mouse move event
- `MouseBaseObjectMoveEventHandler OnMouseUpEvent` -- Mouse up event
- `MouseBaseObjectMoveEventHandler OnMouseDoubleClickEvent` -- Mouse double-click event

### Methods
- `Void Clear()` -- Clear all mouse move/rotate target objects
- `Void Add(Int32 groupId, Int32 index)` -- Add a target object for mouse move/rotate. groupId: 0+
- `List<Int32> GetGroupNode(Int32 groupId)` -- Get node indices in a move/rotate group
- `Void LinkReview(Int32 groupId, Int32 reviewId)` -- Link a review to a move/rotate target group
- `List<Int32> GetLinkedReview(Int32 groupId)` -- Get linked review IDs for a group
- `Void DeleteLinkedReview(Int32 groupId)` -- Delete all linked reviews for a group
- `Void DeleteLinkedReview(Int32 groupId, Int32 reviewId)` -- Delete a specific linked review for a group
- `Int32 GetGroupId(Int32 index)` -- Get group ID for a specified node index
- `Void EnableMode(Boolean enable, MovingOptions option)` -- Enable/disable mouse object move/rotate mode with option
- `Void EnableMode(Boolean enable)` -- Enable/disable mouse object move mode
- `Void EnableCustomPlane(Boolean enable)` -- Enable/disable movement restriction to a custom plane
- `Void SetCustomPlane(Vertex3D position, Vertex3D normal)` -- Set custom plane position and normal
- `Void SetMovingRange(Vertex3D min, Vertex3D max)` -- Set spatial range for mouse object movement
- `Void SetMovingRange(BoundBox3D boundBox)` -- Set spatial range for mouse object movement by bounding box
- `Void AddMove(Int32 nodeIndex, Boolean grip)` -- Add a node to mouse move state. grip: set as move target
- `Void AddMove(List<Int32> nodeIndex, Boolean grip)` -- Add nodes to mouse move state by index list
- `Void AddMove(Node node, Boolean grip)` -- Add a node to mouse move state
- `Void AddMove(List<Node> node, Boolean grip)` -- Add nodes to mouse move state
- `Void ClearMove()` -- Clear mouse move state list
- `Void UpdateMoveBase(Int32 x, Int32 y, Boolean bCenterBase)` -- Set initial value for mouse object move. bCenterBase: center alignment
- `Void UpdateMove(Int32 x, Int32 y)` -- Update mouse object move position
