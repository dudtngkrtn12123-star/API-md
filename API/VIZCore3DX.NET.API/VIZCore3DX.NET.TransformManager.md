## TransformManager (`VIZCore3DX.NET.Manager.TransformManager`)
Base: VIZCoreBase
Transform Manager

### Nested Types

#### HandleModes (Enum)
- `Default` -- Default: axis, rotation, plane movement
- `MoveByAxis` -- Move by axis
- `RotateByAxis` -- Rotate by axis
- `MoveByPlane` -- Move by plane

### Properties
- `Single TranslationInterval { get/set }` -- Move dialog: translation interval. Default: 100mm
- `Single TransformAngle { get/set }` -- Rotate dialog: rotation angle. Default: 90

### Events
- `ObjectRotatedEventHandler OnObjectRotatedEvent` -- Event fired after object rotation by user
- `ObjectMovedEventHandler OnObjectMovedEvent` -- Event fired after object move by user
- `ObjectEventHandler OnHandleDragFinishedEvent` -- Event fired when handle drag is completed

### Methods
- `Void MoveHandleToSelectedObject3D()` -- Move handle center to selected object center
- `Void MoveHandleToPosition(Vector3D position)` -- Move handle to a specified position
- `Void MoveHandleToOsnap()` -- Move handle to Osnap position
- `Object GetHandle()` -- Get the handle object
- `Void RestoreTransform(List<Node> nodes)` -- Reset transform of specified objects
- `Void RestoreTransformAll()` -- Reset all transforms
- `Void RestoreTransform()` -- Reset transform of selected objects
- `Void Move(List<Node> nodes, Single x, Single y, Single z, Boolean zeroBase)` -- Move specified objects. zeroBase: True=from origin, False=from current position
- `Void Move(Vertex3D vertex, Boolean zeroBase)` -- Move selected objects by distance
- `Boolean IsDifferentTranslation()` -- Check if selected objects have different translation from origin
- `Boolean IsDifferentTranslation(List<Int32> index)` -- Check if specified objects (by index) have different translation from origin
- `Boolean IsDifferentTranslation(List<Node> node)` -- Check if specified objects (by node) have different translation from origin
- `Vertex3D GetMovedDistance()` -- Get moved distance of selected objects (returns 0,0,0 if different)
- `Vertex3D GetMovedDistance(List<Int32> index)` -- Get moved distance of specified objects by index
- `Vertex3D GetMovedDistance(List<Node> node)` -- Get moved distance of specified objects by node
- `Void MoveDialog()` -- Show object move dialog
- `Void RotateDialog()` -- Show object rotate dialog
- `Void Rotate(Single x, Single y, Single z, Boolean zeroBase)` -- Rotate selected objects. zeroBase: True=from initial state, False=from current state
- `Vertex3D GetRotatedAngle()` -- Get rotated angle of selected objects
- `Vertex3D GetRotatedAngle(List<Int32> index)` -- Get rotated angle of specified objects by index
- `Vertex3D GetRotatedAngle(List<Node> node)` -- Get rotated angle of specified objects by node
- `Void Rotate(List<Node> nodes, Single x, Single y, Single z, Boolean zeroBase)` -- Rotate specified objects by axis angles
- `Void Rotate(List<Node> node, Vertex3D v1, Vertex3D v2, Single angle, Boolean zeroBase)` -- Rotate specified objects around an axis defined by two points
- `Matrix3D GetTransfromRotateAround(List<Int32> node, Single x, Single y, Single z, Boolean centerOffset)` -- Get computed rotation matrix for specified objects by index
- `Matrix3D GetTransfromRotateAround(List<Node> node, Single x, Single y, Single z, Boolean centerOffset)` -- Get computed rotation matrix for specified objects by node
- `Void MoveTo(List<Node> nodes, Single x, Single y, Single z, Boolean zeroBase)` -- Move specified objects to a position
- `Void MoveTo(List<Node> nodes, Vertex3D position)` -- Move specified objects to a position
- `Void Transform(List<Node> nodes, Matrix3D matrix, Boolean zeroBase)` -- Apply transform matrix to specified objects
- `Matrix3D GetTransform(Node node)` -- Get transform matrix of a specified object
- `Void MoveToTarget(MovingOptions option)` -- Move selected objects with moving options
- `Void MoveToTarget(List<Node> node, MovingOptions option)` -- Move specified objects with moving options
- `Void ShowMatrixDialog()` -- Show matrix dialog
- `Void Scale(List<Node> node, Vector3D scale)` -- Scale specified objects from model center
- `Void Scale(List<Int32> node, Vector3D scale)` -- Scale specified objects by index from model center
- `Void Scale(List<Node> node, Boolean nodeCenter, Vector3D scale)` -- Scale specified objects. nodeCenter: True=from node center, False=from origin
- `Void Scale(List<Int32> node, Boolean nodeCenter, Vector3D scale)` -- Scale specified objects by index. nodeCenter: True=from node center, False=from origin
