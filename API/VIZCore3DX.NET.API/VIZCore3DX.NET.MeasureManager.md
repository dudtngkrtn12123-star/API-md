## MeasureManager (`VIZCore3DX.NET.Manager.MeasureManager`)
Base: VIZCoreBase
Measurement manager. Provides comprehensive measurement capabilities including position, distance, angle, area, intersection, bounding box, projected area, and custom measurement operations.

### Properties

| Property | Type | Description |
|---|---|---|
| `Measures` | `List<MeasureItem>` | Measurement item list |
| `Visible` | `bool` | Show/hide all measurements |

### Events

| Event | Description |
|---|---|
| `OnMeasureIntersectionPointEvent` | Intersection point measurement result event |
| `OnMeasureCreated` | Measurement creation event |
| `OnMeasureDeleted` | Measurement delete event |
| `OnMeasureVisibilityChanged` | Show/hide measurement event |
| `OnMeasureSelectionChanged` | Measurement selection state change event |
| `OnMeasureMoved` | Measurement move event |

### Methods

#### General

| Method | Returns | Description |
|---|---|---|
| `CancelStep()` | `void` | Cancel current measurement step and return to previous step |
| `Clear()` | `void` | Delete all measurements |
| `GetCount()` | `int` | Returns the number of measurement items |
| `GetSelectedCount()` | `int` | Returns the number of selected measurement items |
| `GetSelectedItems()` | `List<MeasureItem>` | Returns the selected measurement item list |
| `GetVisibleItems()` | `List<MeasureItem>` | Returns the visible measurement item list |
| `GetItem(uint id)` | `MeasureItem` | Returns a measurement item by ID |
| `CopySelectedItemTitle(bool displayText)` | `bool` | Copy selected measurement item title to clipboard. displayText=true copies displayed content, false copies value only |
| `UpdatePosition(uint id, MeasurePosition measurePosition, Vertex3D vertex)` | `void` | Update measurement position |

#### Delete

| Method | Returns | Description |
|---|---|---|
| `Delete()` | `void` | Delete selected items |
| `Delete(uint id)` | `void` | Delete a measurement item by ID |
| `Delete(List<uint> ids)` | `void` | Delete measurement items by ID list |
| `Delete(List<MeasureItem> items)` | `void` | Delete measurement items by item list |

#### Select

| Method | Returns | Description |
|---|---|---|
| `Select(uint id, bool selection, bool animation, bool addSelection)` | `void` | Select/deselect a measurement item with animation and add-selection options |
| `Select(List<uint> ids, bool selection)` | `void` | Select/deselect measurement items by ID list |
| `Select(List<MeasureItem> items, bool selection)` | `void` | Select/deselect measurement items by item list |
| `Select(bool selection)` | `void` | Select/deselect all measurement items |

#### Show/Hide

| Method | Returns | Description |
|---|---|---|
| `Show(List<MeasureItem> items, bool visible)` | `void` | Show/hide measurement items |
| `Show(List<uint> ids, bool visible)` | `void` | Show/hide measurement items by ID list |
| `Show(uint id, bool visible)` | `void` | Show/hide a measurement item by ID |
| `Show(bool visible)` | `void` | Show/hide all measurement items |

#### Style

| Method | Returns | Description |
|---|---|---|
| `GetStyle()` | `MeasureStyle` | Returns the default measurement style |
| `GetStyle(uint id)` | `MeasureStyle` | Returns the style of a specified measurement item |
| `GetStyle(MeasureItem measure)` | `MeasureStyle` | Returns the style of a specified measurement item |
| `SetStyle(MeasureStyle style)` | `void` | Set the default measurement style |
| `SetStyle(uint id, MeasureCustomStyle style)` | `void` | Set style for a specified measurement item |
| `SetStyle(List<uint> id, MeasureStyle style)` | `void` | Set style for specified measurement items by ID list |
| `SetStyle(List<MeasureItem> measure, MeasureCustomStyle style)` | `void` | Set style for specified measurement items |
| `ShowStyleDialog(List<MeasureItem> items)` | `DialogResult` | Show style dialog for measurement items |

#### Position Measurement

| Method | Returns | Description |
|---|---|---|
| `AddPosition()` | `void` | Position (coordinate) measurement |
| `AddPosition(Vector3D position)` | `void` | Position measurement at specified coordinates (text position selected by user) |

#### Distance Measurement

| Method | Returns | Description |
|---|---|---|
| `AddDistance()` | `void` | Distance measurement |
| `AddDistance(Vector3D position1, Vector3D position2)` | `void` | Distance measurement between two points (text position selected by user) |
| `AddPointPointDistance()` | `void` | Point-to-point distance measurement |
| `AddDistancePointToMultiPoint()` | `void` | Point (line, surface) to multiple points distance measurement |
| `AddDistancePointToPointByCustomLineAxis()` | `void` | Reference line direction point-to-point distance measurement |
| `AddDistanceParallelPlane()` | `void` | Parallel plane distance measurement |
| `AddDistanceMinimum()` | `void` | Minimum distance measurement between two objects |
| `AddDistanceBOP()` | `void` | BOP: Shortest distance between cylinder and vertical surface |
| `AddDistanceCOP()` | `void` | COP: Distance from cylinder center to vertical surface |
| `AddDistanceAxialDirectionXYZ()` | `void` | Axial direction distance (all axes) |
| `AddDistanceAxialDirectionX()` | `void` | X-axis direction distance |
| `AddDistanceAxialDirectionX(Vector3D position1, Vector3D position2)` | `void` | X-axis direction distance between two points (text position selected by user) |
| `AddDistanceAxialDirectionY()` | `void` | Y-axis direction distance |
| `AddDistanceAxialDirectionY(Vector3D position1, Vector3D position2)` | `void` | Y-axis direction distance between two points (text position selected by user) |
| `AddDistanceAxialDirectionZ()` | `void` | Z-axis direction distance |
| `AddDistanceAxialDirectionZ(Vector3D position1, Vector3D position2)` | `void` | Z-axis direction distance between two points (text position selected by user) |
| `AddDistanceContinuous()` | `void` | Continuous distance measurement |
| `AddDistanceContinuousAxialDirectionX()` | `void` | X-axis direction continuous distance |
| `AddDistanceContinuousAxialDirectionY()` | `void` | Y-axis direction continuous distance |
| `AddDistanceContinuousAxialDirectionZ()` | `void` | Z-axis direction continuous distance |

#### Angle Measurement

| Method | Returns | Description |
|---|---|---|
| `AddAngle()` | `void` | Angle measurement |
| `AddAngle(Vertex3D basePosition, Vertex3D position1, Vertex3D position2)` | `void` | Angle measurement with specified base (origin), position1, and position2 (text position selected by user) |
| `AddPlanePlaneAngle()` | `void` | Plane-to-plane angle measurement |
| `AddMeasure()` | `void` | Automatic measurement |

#### Area Measurement

| Method | Returns | Description |
|---|---|---|
| `AddArea()` | `void` | Area measurement |

#### Intersection Measurement

| Method | Returns | Description |
|---|---|---|
| `AddIntersectionOfLineAndPlane(bool repeatPickSurface, bool customMode)` | `void` | Measure intersection of a line and a plane. repeatPickSurface: repeat surface selection mode. customMode: true = not registered on screen (fires event), false = registered on screen |
| `AddCylinderCylinderAxisCrossPoint()` | `void` | Measure intersection point between two cylinders |
| `AddCylinderCylinderAxisCrossPoint(int index1, int index2)` | `void` | Measure intersection point between two cylinders by node index (text position selected by user) |

#### Bounding Box Measurement

| Method | Returns | Description |
|---|---|---|
| `AddBoundBox(bool useOBB, bool useReferenceSurface, bool useUserAxis)` | `void` | Bounding box size measurement. useOBB: minimum bounding box, useReferenceSurface: surface-based, useUserAxis: user reference axis |
| `AddBoundBoxByPlane()` | `void` | Surface-based bounding box size measurement |

#### Sphere/Circle Measurement

| Method | Returns | Description |
|---|---|---|
| `AddSphereCenter()` | `void` | Sphere center measurement |
| `AddSphereRadius()` | `void` | Sphere radius measurement |
| `Add3PointCircleRadius()` | `void` | Radius measurement from three points forming a circle |
| `AddCylinderCircleRadius()` | `void` | Cylinder radius measurement |

#### Cross-Section Measurement

| Method | Returns | Description |
|---|---|---|
| `AddGeoISPlaneEdgeHeight()` | `void` | Cross-section reference line distance measurement. Measures vertical distance from reference line to cross-section geometry using sections |

#### Custom Measurements

| Method | Returns | Description |
|---|---|---|
| `AddCustom3PointAngle(Vertex3D basePosition, Vertex3D position1, Vertex3D position2)` | `int` | Custom 3-point angle measurement. Returns measurement (review) ID |
| `AddCustom3PointAngle(Vertex3D basePosition, Vertex3D position1, Vertex3D position2, float offsetValue, int textHeight, Color textColor, Color backgroundColor, int decimalPoint)` | `int` | Custom 3-point angle measurement with display options |
| `AddCustomDistance(Vector3D position1, Vector3D position2, float yOffset)` | `int` | Custom distance measurement with text offset. Returns measurement ID |
| `AddCustomAxisDistance(Axis axis, Vertex3D position1, Vertex3D position2)` | `int` | Custom axial direction distance measurement |
| `AddCustomDistanceUserAxis(Vertex3D position1, Vertex3D position2, Vertex3D axis)` | `int` | Custom user-axis direction distance measurement |
| `AddCustomMultiPointDistance(List<Vertex3D> positions, List<Vertex3D> directions, Vertex3D offsetDirection, float offsetValue, int textHeight, Color textColor, Color backgroundColor, int decimalPoint)` | `int` | Custom continuous distance measurement with full display options |
| `AddCustomPosition(Vertex3D position)` | `int` | Custom position measurement. Returns measurement ID |
| `AddCustomLinkedDistance(List<Vertex3D> position)` | `int` | Custom continuous distance measurement |
| `AddCustomLinkedDistanceAxis(Axis axis, List<Vertex3D> position)` | `int` | Custom axial (X, Y, Z) continuous distance measurement |
| `AddCustomMinimumDistanceNodeToNode(List<int> index1, List<int> index2)` | `int` | Custom minimum distance measurement between two node groups |
| `AddCustomMinimumDistancePointToNode(Axis axis, Vertex3D position, List<int> index)` | `int` | Custom axial minimum distance from point to node |
| `AddCustomBoundBox(List<int> index)` | `int` | Custom bounding box measurement |
| `AddCustomBoundBoxByPlane(List<int> index, Vector3D normal)` | `int` | Custom surface-direction bounding box measurement by node index |
| `AddCustomBoundBoxByPlane(List<Node> node, Vector3D normal)` | `int` | Custom surface-direction bounding box measurement by node |
| `AddCustomLinkedArea(List<Vertex3D> position)` | `int` | Custom area measurement |
| `AddCustomCylinderCylinderAxisCrossPoint(int index1, int index2)` | `int` | Custom cylinder-cylinder intersection point measurement. Returns measurement ID |

#### Get BoundBox Vertex

| Method | Returns | Description |
|---|---|---|
| `GetBoundBoxVertex(List<int> index)` | `BoundBoxParameter` | Returns bounding box vertex coordinates by node index |
| `GetBoundBoxVertex(List<Node> node)` | `BoundBoxParameter` | Returns bounding box vertex coordinates by node |
| `GetBoundBoxByPlaneVertex(List<int> index, Vector3D normal)` | `BoundBoxParameter` | Returns surface-based bounding box vertex coordinates by node index and normal |
| `GetBoundBoxByPlaneVertex(List<Node> node, Vector3D normal)` | `BoundBoxParameter` | Returns surface-based bounding box vertex coordinates by node and normal |

#### Projected Area

| Method | Returns | Description |
|---|---|---|
| `AddProjectedArea()` | `int` | Add projected area for current view. Returns measurement ID |
| `AddProjectedArea(Planes plane)` | `int` | Add projected area for specified plane |
| `GetProjectedArea(int reviewID)` | `ProjectedAreaInfo` | Returns projected area info by review ID. Returns null on failure |
| `GetProjectedArea()` | `ProjectedAreaInfo` | Returns projected area info for the current view. Returns null on failure |
| `GetProjectedArea(Planes plane)` | `ProjectedAreaInfo` | Returns projected area info for specified plane. Returns null on failure |
| `AddProjectedAreaByPickSurface()` | `void` | Add projected area by surface selection |
| `ShowProjectedAreaLabel(bool projectedArea, bool innerArea, bool outerArea)` | `void` | Show/hide projected area result labels by type |
| `GetProjectedAreaLabelVisibleStatus(int kind)` | `bool` | Returns visibility status of projected area label by type (0=projected, 1=inner, 2=outer) |

#### Export/Import

| Method | Returns | Description |
|---|---|---|
| `ExportJson(string path)` | `bool` | Export measurements to JSON format |
| `ImportJson(string path)` | `bool` | Import measurements from JSON format |
