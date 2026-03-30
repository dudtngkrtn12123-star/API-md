# Data Types (`VIZCore3DX.NET.Data`)

---

## Node

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Constructors
- `Node()`
- `Node(Int32 entityID, Int32 index)`

### Properties
- `Int32 ChildCount { get }` — Child node count
- `Int32 Depth { get }` — Node depth
- `Int32 EntityID { get }` — Entity ID
- `Int32 Index { get }` — Node index
- `NodeKind Kind { get }` — Node kind (Assembly/Part/Body)
- `Matrix3D Matrix { get }` — Node transformation matrix
- `String NodeName { get }` — Node name
- `String NodePath { get }` — Full node path
- `Int32 ParentIndex { get }` — Parent node index
- `Boolean Selected { get }` — Selection state
- `Boolean Visible { get }` — Visibility state

### Methods
- `Void CopyNodeNameToClipboard()` — Copy node name to clipboard
- `Void FillData(VIZCore3DXControl vizctrl)` — Fill node data with control reference
- `Void FillData()` — Fill node data
- `BoundBox3D GetBoundBox()` — Get bounding box
- `Vertex3D GetCenter()` — Get center point
- `List<Node> GetChildObject3d(Object3DChildOption option)` — Get child objects
- `Color GetColor()` — Get node color
- `GeometryProperty GetGeometryProperty()` — Get geometry property
- `Int32 GetInstanceID()` — Get instance ID
- `Int32 GetMeshCount()` — Get mesh count
- `Node GetParent()` — Get parent node
- `String GetParentName()` — Get parent node name
- `List<Node> GetStructure()` — Get structure hierarchy
- `Dictionary<String, String> GetUDA()` — Get UDA key-value pairs
- `String GetValidFileName(String replaceChar)` — Get valid file name
- `Void Move(Single x, Single y, Single z, Boolean zeroBase)` — Move node
- `Void Move(Vector3D distance, Boolean zeroBase)` — Move node by vector
- `Void MoveTo(Vector3D v)` — Move node to position
- `Void MoveTo(Single x, Single y, Single z)` — Move node to coordinates
- `Void Rename(String name)` — Rename node
- `Void ResetColor()` — Reset color to default
- `Void ResetTransform()` — Reset transform
- `Void ResetTransparency()` — Reset transparency
- `Void Rotate(Single x, Single y, Single z, Boolean zeroBase)` — Rotate node
- `Void SetColor(Color color)` — Set node color
- `Void SetTransparency(Int32 transparency)` — Set transparency (0-100)
- `String[] SplitNodeName(String separator)` — Split node name
- `Void Transform(Matrix3D matrix, Boolean zeroBase)` — Apply matrix transform
- `Void TrasformByRawMatrix(Matrix3D matrix)` — Apply raw matrix transform
- `BoundBox3D GetBoundBoxAABB()` — Get AABB bounding box
- `List<Vertex3D> GetFacet()` — Get facet vertices

---

## Vertex3D

3D point/vertex class.

### Constructors
- `Vertex3D()`
- `Vertex3D(Single x, Single y, Single z)`
- `Vertex3D(String x, String y, String z)`
- `Vertex3D(Int32 x, Int32 y, Int32 z)`
- `Vertex3D(Double x, Double y, Double z)`
- `Vertex3D(Vertex3D v)` — Copy constructor
- `Vertex3D(String str, String separator)` — Parse from string (e.g. "100,200,300" with ",")
- `Vertex3D(Vector3 vector)` — From System.Numerics.Vector3

### Properties
- `Single X { get/set }` — X coordinate
- `Single Y { get/set }` — Y coordinate
- `Single Z { get/set }` — Z coordinate

### Operators
- `Vertex3D + Vertex3D` → `Vertex3D`
- `Vertex3D + Vector3D` → `Vertex3D`
- `Vertex3D + Single` → `Vertex3D`
- `Vertex3D - Vertex3D` → `Vertex3D`
- `Vertex3D - Vector3D` → `Vertex3D`
- `Vertex3D - Single` → `Vertex3D`
- `Vertex3D * Single` → `Vertex3D`
- `Vertex3D / Single` → `Vertex3D`

### Methods
- `Single Magnitude()` — Vector magnitude
- `Single Length()` — Vector length
- `Single Distance(Vertex3D v)` — Distance to another vertex
- `Void Normalize()` — Normalize in place
- `Vertex3D GetNormalized()` — Get normalized copy
- `Vertex3D GetNormalized(Vertex3D v)` — Get normal vector between two vertices
- `Single Dot(Vertex3D v)` — Dot product
- `static Single Dot(Vertex3D v1, Vertex3D v2)` — Static dot product
- `Vertex3D Cross(Vertex3D v)` — Cross product
- `static Vertex3D Cross(Vertex3D v1, Vertex3D v2)` — Static cross product
- `static Boolean Equal(Vertex3D v1, Vertex3D v2)` — Equality check
- `Boolean IsZero()` — Check if zero
- `Boolean BuildAxis(Vertex3D& v1, Vertex3D& v2, Vertex3D& v3)` — Build coordinate axes
- `Vertex3D PointToPoint(Vertex3D v1, Single length)` — Point at distance toward target
- `Vertex3D PointToPoint(Vector3D v1, Single length)` — Point at distance in direction
- `static Vertex3D TriangleNormal(Vertex3D v1, Vertex3D v2, Vertex3D v3)` — Triangle normal
- `Vertex3D PointToVector(Vertex3D normal, Single length)` — Point at distance along normal
- `Vertex3D Clone()` — Clone
- `Byte[] ToBiniry()` — To binary
- `String ToString()` — To string
- `Void Set(Single x, Single y, Single z)` — Set values
- `Void Set(Int32 x, Int32 y, Int32 z)` — Set values (int)
- `Void SetZero()` — Set to zero
- `Double AngleTo(Vertex3D v)` — Angle to another vertex (radians)
- `Vertex3D AddValue(Axis axis, Single vals)` — Add value to axis
- `static List<Vertex3D> GetVertexList(String vertex)` — Parse comma-separated string to list
- `static Single[] GetVertexFloatArray(List<Vertex3D> items)` — Convert list to float array
- `static Vertex3D FromVector3D(Vector3D vector)` — From Vector3D
- `Vector3D ToVector3D()` — To Vector3D
- `Int32 XToInt32()` — X as Int32
- `Int32 YToInt32()` — Y as Int32
- `Int32 ZToInt32()` — Z as Int32
- `Double XToDouble()` — X as Double
- `Double YToDouble()` — Y as Double
- `Double ZToDouble()` — Z as Double
- `static List<Vertex3D> StringToList(String pointString, String[] separatingString)` — Parse multi-point string

---

## Vector3D

3D direction vector class.

### Constructors
- `Vector3D()`
- `Vector3D(Single x, Single y, Single z)`
- `Vector3D(String x, String y, String z)`
- `Vector3D(Int32 x, Int32 y, Int32 z)`
- `Vector3D(Double x, Double y, Double z)`
- `Vector3D(Vertex3D v)`
- `Vector3D(Vector3D v)` — Copy constructor
- `Vector3D(Single[] v)`
- `Vector3D(Vector3 vector)`

### Properties
- `Single X { get/set }`
- `Single Y { get/set }`
- `Single Z { get/set }`

### Methods
- `Vector3D AddValue(Axis axis, Single vals)` — Add value to specified axis
- `Double AngleTo(Vector3D vector)` — Angle between vectors
- `Boolean BuildAxis(Vector3D& v1, Vector3D& v2, Vector3D& v3)` — Build coordinate axes
- `Vector3D Clone()` — Clone
- `Vector3D Cross(Vector3D vector)` — Cross product
- `static Vector3D Cross(Vector3D v1, Vector3D v2)` — Static cross product
- `Single Distance(Vector3D vector)` — Distance
- `Single Dot(Vector3D vector)` — Dot product
- `static Single Dot(Vector3D v1, Vector3D v2)` — Static dot product
- `Boolean Equal(Vector3D vector)` — Equality check
- `static Boolean Equal(Vector3D v1, Vector3D v2)` — Static equality check
- `static Vector3D FromVertex3D(Vertex3D v)` — From Vertex3D
- `Single GetAngleBetweenVectorInDegree(Vector3D vector)` — Angle in degrees
- `static Vector3D GetDirectionVector(Vertex3D a, Vertex3D b)` — Direction vector between points
- `Vector3D GetNormalized()` — Get normalized copy
- `static Single[] GetVectorFloatArray(List<Vector3D> items)` — To float array
- `static List<Vertex3D> GetVertexList(String vertex)` — Parse string to vertex list
- `Boolean IsZero()` — Check if zero
- `Single Length()` — Length
- `Single Magnitude()` — Magnitude
- `static Vector3D Max(Vector3D v1, Vector3D v2)` — Component-wise max
- `Void Max(Vector3D vector)` — Update to component-wise max
- `Void Min(Vector3D vector)` — Update to component-wise min
- `static Vector3D Min(Vector3D v1, Vector3D v2)` — Component-wise min
- `Void Normalize()` — Normalize in place
- `Vector3D PointToPoint(Vector3D vector, Single length)` — Point at distance toward target
- `Vector3D PointToVector(Vector3D vector, Single length)` — Point at distance in direction
- `Void Set(Int32 x, Int32 y, Int32 z)` — Set values
- `Void Set(Single x, Single y, Single z)` — Set values
- `Void SetZero()` — Set to zero
- `Byte[] ToBiniry()` — To binary
- `String ToString()` — To string
- `Vertex3D ToVertex3D()` — To Vertex3D
- `Double XToDouble()` / `Int32 XToInt32()` — X conversions
- `Double YToDouble()` / `Int32 YToInt32()` — Y conversions
- `Double ZToDouble()` / `Int32 ZToInt32()` — Z conversions

---

## Matrix3D

4x4 transformation matrix class.

### Constructors
- `Matrix3D()`
- `Matrix3D(String matrix)` — Parse comma-separated string
- `Matrix3D(Single[] matrix)` — From float array (16 elements)
- `Matrix3D(List<Single> matrix)` — From float list
- `Matrix3D(Single m11..m44)` — 16 individual float values
- `Matrix3D(Matrix4 matrix)` — From internal Matrix4

### Properties
- `Single[,] Matrix { get }` — 4x4 matrix data

### Operators
- `Matrix3D * Vector3D` → `Vector3D` — Transform vector
- `Matrix3D * Matrix3D` → `Matrix3D` — Matrix multiply

### Methods

#### Identity / Clone
- `Void Identity()` — Set to identity matrix
- `Matrix3D Clone()` — Clone matrix
- `Void Flip()` — Flip matrix

#### Rotation
- `Void SetRotate(Double x, Double y, Double z, AngleFormat format)` — Set rotation XYZ
- `Void SetRotate(List<Single> angle, AngleFormat format)` — Set rotation from list
- `Void SetRotate(Single[] angle, AngleFormat format)` — Set rotation from array
- `Void SetRotateX(Double angle, AngleFormat format, Boolean reset)` — Rotate around X axis
- `Vertex3D SetRotateX(Vertex3D v, Double angle, AngleFormat format, Boolean reset)` — Rotate vertex around X
- `Void SetRotateY(Double angle, AngleFormat format, Boolean reset)` — Rotate around Y axis
- `Vertex3D SetRotateY(Vertex3D v, Double angle, AngleFormat format, Boolean reset)` — Rotate vertex around Y
- `Void SetRotateZ(Double angle, AngleFormat format, Boolean reset)` — Rotate around Z axis
- `Vertex3D SetRotateZ(Vertex3D v, Double angle, AngleFormat format, Boolean reset)` — Rotate vertex around Z
- `Void SetMatrixRotateAxis(Vertex3D vAxis, Double angle)` — Rotate around arbitrary axis
- `Void SetMatrixRotateAxis(Vector3D vAxis, Double angle, AngleFormat format)` — Rotate around axis with format
- `Void SetRotationFromAxis(Vertex3D v1, Vertex3D v2, Single angleRad)` — Rotate around axis defined by two points

#### Translation
- `Void AddTranslate(Single x, Single y, Single z)` — Add translation
- `Void SetTranslate(Single x, Single y, Single z, Boolean reset)` — Set translation
- `Void SetTranslate(List<Single> translation, Boolean reset)` — Set translation from list
- `Void SetTranslate(Vector3D vector, Boolean reset)` — Set translation from vector
- `Void SetTranslate(Single[] translation, Boolean reset)` — Set translation from array

#### Axis Transform
- `Void SetAxisTransform(Vertex3D vX, Vertex3D vY, Vertex3D vZ, Boolean reset)` — Set axis transform (Vertex3D)
- `Void SetAxisTransform(Vector3D vX, Vector3D vY, Vector3D vZ, Boolean reset)` — Set axis transform (Vector3D)
- `static Matrix3D GetAxisTransform(Vertex3D vX, Vertex3D vY, Vertex3D vZ)` — Get axis transform (Vertex3D)
- `static Matrix3D GetAxisTransform(Vector3D vX, Vector3D vY, Vector3D vZ)` — Get axis transform (Vector3D)

#### Get Rotate Matrix
- `static Matrix3D GetRotateMatrix(Vertex3D v1, Vertex3D v2)` — Rotation matrix between vertices
- `static Matrix3D GetRotateMatrix(Vector3D v1, Vector3D v2)` — Rotation matrix between vectors

#### Decomposition
- `Vector3D GetTranslate()` — Get translation component
- `Vector3D GetRotation()` — Get rotation (Euler angles)
- `Vector3D GetRotation_V2()` — Get rotation V2
- `Vector3D GetScale()` — Get scale component
- `Matrix3D GetInverse()` — Get inverse matrix

#### Conversion
- `String ToString()` — To comma-separated string
- `String ToStirng(String splitterChar)` — To string with custom separator
- `Single[] ToArray()` — To float array
- `List<Single> ToList()` — To float list
- `static Matrix3D FromString(String matrix, String separator)` — Parse from string

#### Angle Conversion
- `static Single DegreesToRadians(Single degree)` — Degrees to radians
- `static Single DegreesToRadians(Double degree)` — Degrees to radians (double)
- `static Single RadiansToDegrees(Single radian)` — Radians to degrees
- `static Single RadiansToDegrees(Double radian)` — Radians to degrees (double)

---

## BoundBox3D

Axis-aligned bounding box.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Constructors
- `BoundBox3D()`
- `BoundBox3D(Vertex3D min, Vertex3D max)`
- `BoundBox3D(Vector3D min, Vector3D max)`
- `BoundBox3D(Single x1, Single y1, Single z1, Single x2, Single y2, Single z2)`
- `BoundBox3D(String x1, String y1, String z1, String x2, String y2, String z2)`
- `BoundBox3D(Single[] min, Single[] max)`
- `BoundBox3D(String minmax)` — Parse from string
- `BoundBox3D(Vertex3D center, Single xLength, Single yLength, Single zLength)`

### Properties
- `Single MinX/MinY/MinZ { get/set }` — Min corner
- `Single MaxX/MaxY/MaxZ { get/set }` — Max corner
- `Single CenterX/CenterY/CenterZ { get }` — Center point
- `Single LengthX/LengthY/LengthZ { get }` — Dimensions
- `Single Distance { get }` — Diagonal distance
- `Single MaxLength { get }` — Max axis length
- `Single MaxLengthXY { get }` — Max XY length
- `Boolean ResetData { get }` — Is reset/empty

### Methods
- `Void AddBox(BoundBox3D box)` — Expand to contain box
- `Boolean Contains(Vertex3D v)` — Point containment test
- `Boolean Contains(Vertex3D v, Boolean xAxis, Boolean yAxis, Boolean zAxis)` — Axis-specific containment
- `Boolean Equals(BoundBox3D box, Boolean precision)` — Equality check
- `Vertex3D GetCenter()` — Get center
- `Vertex3D GetVertexMin()` / `Vertex3D GetVertexMax()` — Get min/max vertices
- `Single[] GetVertexArrayMin()` / `Single[] GetVertexArrayMax()` — Get as arrays
- `Boolean IsRangeCollide(BoundBox3D box, Single range)` — Range collision test
- `Boolean IsReasonable()` — Reasonableness check
- `Boolean IsValid()` / `Boolean IsValid(Boolean setZero)` — Validity check
- `Void Set(...)` — Set bounds (multiple overloads)
- `BoundBox3D[] Subtract(BoundBox3D box)` — Subtract box
- `Single[] ToArray()` / `List<Single> ToList()` — Convert
- `String ToString()` / `ToStringLength()` / `ToStringMax()` / `ToStringMin()` — String representations

---

## CameraData

Camera state data.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Constructor
- `CameraData()`

### Properties
- `Vertex3D CameraDirection { get/set }` — Camera direction
- `Single Depth { get/set }` — Camera depth
- `Vertex3D EyePosition { get/set }` — Eye position
- `Matrix3D Matrix { get/set }` — Camera matrix
- `BoundBox3D ModelBoundBox { get/set }` — Model bounding box
- `Vertex3D ModelCenter { get/set }` — Model center
- `Vertex3D PivotPosition { get/set }` — Pivot position
- `Projections ProjectionType { get/set }` — Projection type
- `Vertex3D RotatePivot { get/set }` — Rotate pivot
- `Vertex3D UpDirection { get/set }` — Up direction
- `Single Zoom { get/set }` — Zoom level

### Methods
- `Void ConvertToMobile()` — Convert to mobile format
- `Void ConvertToVIZZARD()` — Convert to VIZZARD format

---

## SelectionBox

Selection box data.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `BoundBox3D BoundBox { get }` — Bounding box
- `Color FaceColor { get/set }` — Face color
- `Color FontColor { get/set }` — Font color
- `SelectionBoxFontSize FontSize { get/set }` — Font size
- `Int32 GroupId { get }` — Group ID
- `Int32 ID { get }` — Selection box ID
- `String Label { get/set }` — Label text
- `Color LineColor { get/set }` — Line color
- `Vertex3D MaxPoint { get }` — Max corner
- `Vertex3D MinPoint { get }` — Min corner
- `Boolean Show { get }` — Visibility
- `String Title { get }` — Title

### Methods
- `Boolean ExportVIZ(String path, Boolean keepStructure)` — Export to VIZ
- `Void Update(Vertex3D min, Vertex3D max)` — Update bounds
- `List<Int32> GetObject3DIndex()` — Get contained object indices
- `List<Node> GetObject3D()` — Get contained objects

---

## SectionItem (Section)

Section plane item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Constructor
- `Section()`

### Properties
- `BoundBox3D BoundBox { get }` — Section bounding box
- `Int32 ID { get }` — Section ID
- `Boolean IsEnabled { get }` — Enabled state
- `Boolean IsSelected { get }` — Selected state
- `Boolean IsShown { get }` — Shown state
- `Boolean IsValid { get }` — Valid state
- `SectionPlaneDirectionType PlaneDirection { get }` — Plane direction
- `List<SectionPlane> Planes { get }` — Section planes
- `SectionTypes SectionType { get }` — Section type
- `String Title { get }` — Title
- `Boolean Visible { get }` — Visibility

### Methods
- `Void Enable(Boolean enable)` — Enable/disable
- `Void Select(Boolean enable)` — Select/deselect
- `Void Show(Boolean visible)` — Show/hide
- `List<Node> GetObject3D()` — Get contained objects
- `Boolean ExportVIZX(String path)` — Export section to VIZX

---

## SectionPlane

Individual section plane.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Vertex3D Center { get }` — Plane center
- `ClippingTypes Clipping { get }` — Clipping type
- `SectionAreaKind SectionAreaKind { get }` — Section area kind
- `Int32 EdgeCount { get }` — Edge count
- `Int32 ID { get }` — Plane ID
- `Boolean IsValid { get }` — Valid state
- `Vector3D Normal { get }` — Plane normal
- `Vector3D Position { get }` — Plane position
- `SectionPlanePositionType PositionType { get }` — Position type
- `Int32 SectionID { get }` — Parent section ID
- `Boolean Selected { get }` — Selected state
- `String Title { get }` — Title
- `Boolean Visible { get }` — Visibility

---

## NoteItem

Note annotation item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `CameraData CameraState { get }` — Camera state at creation
- `String Category { get }` — Note category
- `NoteCustomStyle CustomStyle { get }` — Custom style
- `String Description { get }` — Description
- `Int32 Flag { get }` — Custom flag
- `Int32 ID { get }` — Note ID
- `Boolean IsDeleted { get }` — Deleted state
- `Boolean IsMovable { get/set }` — Movable state
- `Boolean IsSelectable { get/set }` — Selectable state
- `NoteKind Kind { get }` — Note kind (Surface/3D/2D)
- `List<NoteItem> OverlappingItems { get/set }` — Overlapping notes
- `List<Vertex3D> Positions { get }` — Position points
- `SizeF ScreenDisplaySize { get }` — Screen display size
- `PointF ScreenPosition { get }` — Screen position
- `Boolean Selected { get }` — Selected state
- `Object Tag { get/set }` — User tag data
- `String Title { get }` — Note text
- `Boolean Visible { get }` — Visibility

### Methods
- `Void UpdateText(String title)` — Update note text
- `Void UpdatePosition(NotePosition position, Vertex3D vertex)` — Update position
- `Void SetStyle(NoteCustomStyle style)` — Apply custom style

---

## MeasureItem

Measurement item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `CameraData CameraState { get }` — Camera state at creation
- `String Category { get }` — Measure category
- `MeasureCustomStyle CustomStyle { get }` — Custom style
- `String Description { get }` — Description
- `Int32 ID { get }` — Measure ID
- `Boolean IsDeleted { get }` — Deleted state
- `Boolean IsMovable { get/set }` — Movable state
- `Boolean IsSelectable { get/set }` — Selectable state
- `Boolean IsValid { get }` — Valid state
- `MeasureType Type { get }` — Measure type
- `List<Vertex3D> Position { get }` — Position points
- `Boolean Selected { get }` — Selected state
- `Object Tag { get/set }` — User tag data
- `String Title { get }` — Measure text
- `Boolean Visible { get }` — Visibility

### Methods
- `Void UpdateText(String title)` — Update text
- `Void UpdatePosition(MeasurePosition position, Vertex3D vertex)` — Update position
- `Void SetStyle(MeasureCustomStyle customStyle)` — Apply custom style

---

## ReviewItem

Review item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Constructor
- `ReviewItem()`

### Properties
- `String Description { get }` — Description
- `Int32 ID { get }` — Review ID
- `ReviewKind Kind { get }` — Review kind
- `Int32 ParentID { get }` — Parent ID
- `Boolean Selected { get }` — Selected state
- `String Title { get }` — Title
- `Boolean Visible { get }` — Visibility

### Methods
- `Image GetSnapshotImage()` — Get snapshot image

---

## SnapshotItem

Snapshot/user view item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `CameraData CameraState { get }` — Camera state
- `Int32 ID { get }` — Snapshot ID
- `Image Image { get }` — Preview image
- `Int32 SketchCount { get }` — Sketch count
- `String Title { get }` — Title

### Methods
- `Void Restore()` — Restore snapshot view

---

## ClashTest

Clash test configuration.

### Properties
- `Int32 ID { get }` — Test ID
- `String Title { get/set }` — Test title
- `List<Node> GroupA { get/set }` — Group A nodes
- `List<Node> GroupB { get/set }` — Group B nodes
- `Single Tolerance { get/set }` — Tolerance value

---

## ClashTestResultItem

Clash test result item.

### Properties
- `Int32 ID { get }` — Result ID
- `Node NodeA { get }` — Clashing node A
- `Node NodeB { get }` — Clashing node B
- `Single Distance { get }` — Clash distance

---

## Object3DProperty

Single object geometry property.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `String AssemblyPath { get }` — Assembly path
- `Vertex3D CenterPoint { get }` — Center point
- `String Density { get }` — Density
- `String Mass { get }` — Mass
- `Vertex3D MassCenterPoint { get }` — Mass center point
- `Vertex3D MaxPoint { get }` / `Vertex3D MinPoint { get }` — Bound points
- `String PartName { get }` — Part name
- `SizeToAxis SizeAxis { get }` — Size by axis
- `String SurfaceArea { get }` / `String SurfaceAreaRawData { get }` — Surface area
- `String Volume { get }` / `String VolumeRawData { get }` — Volume
- `String Weight { get }` — Weight

### Methods
- `BoundBox3D GetBoundBox()` — Get bounding box
- `Void SetDensity(Single density)` — Set density

---

## Objects3DProperty

Multiple objects geometry property (same structure as Object3DProperty).

---

## SettingItems

Application setting items.

### Properties
_(See existing API.md — 60+ toolbar/rendering/cache setting properties)_

---

## FrameItem

Grid frame item.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Axis Axis { get }` — Grid axis
- `Int32 GridID { get }` — Grid ID
- `String Label { get }` — Label
- `String LabelStr { get/set }` — Label string
- `Single Offset { get }` — Offset value

---

## ModelInformation

Model statistics.

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Int32 AssemblyNodeCount { get/set }` — Assembly node count
- `Int32 BodyNodeCount { get/set }` — Body node count
- `SizeToAxis LengthBBox { get/set }` — BBox dimensions
- `Int32 LinkNodeCount { get/set }` — Link node count
- `Int32 LockedNodeCount { get/set }` — Locked node count
- `Vertex3D MaxBBox { get/set }` / `Vertex3D MinBBox { get/set }` — BBox bounds
- `Int32 MeshCount { get/set }` — Mesh count
- `Int32 NodeCount { get/set }` — Total node count
- `Int32 PartNodeCount { get/set }` — Part node count
- `Int32 SelectedNodeCount { get/set }` / `Int32 SelectedTopNodeCount { get/set }` — Selected counts
- `Int32 UnloadNodeCount { get/set }` — Unloaded node count
- `Int32 XmlNodeCount { get/set }` — XML node count

---

## SelectionBoxController

Selection box axis controller.

### Properties
- `Boolean XAxis { get }` / `Boolean YAxis { get }` / `Boolean ZAxis { get }` — Axis states

---

## MeasureCustomStyle

Custom style for individual measure items.

### Properties
- `Color BoxFillColor { get/set }` — Box fill color
- `Color BoxStrokeColor { get/set }` — Box stroke color
- `Color TextColor { get/set }` — Text color
- `HorizontalAlignment TextHorizontalAlignment { get/set }` — Text alignment
- `TextSizeType TextSize { get/set }` — Text size
- `Color LineStrokeColor { get/set }` — Line color
- `StrokePattern LineStrokePattern { get/set }` — Line pattern
- `Single LineStrokeThickness { get/set }` — Line thickness
- `AreaUnit AreaUnit { get/set }` — Area unit
- `AuxiliaryLineType AuxiliaryLineType { get/set }` — Auxiliary line type
- `Byte DecimalPlace { get/set }` — Decimal places
- `Boolean IsAxisDistanceEnabled { get/set }` — Show axis distances (dx/dy/dz)
- `Boolean IsGridCoordinateEnabled { get/set }` — Show grid coordinates
- `Boolean IsTypeEnabled { get/set }` — Show measurement type
- `Boolean IsUnitEnabled { get/set }` — Show units
- `LengthUnit LengthUnit { get/set }` — Length unit

---

## MeasureStyle

Default measure style (extends MeasureCustomStyle with highlight/selection colors).

### Additional Properties
- `Color ArrowColor { get/set }` — Arrow color
- `Single ArrowHeadSize { get/set }` — Arrow head size
- `Color HighlightedBoxFillColor { get/set }` — Highlighted fill
- `Color HighlightedBoxStrokeColor { get/set }` — Highlighted stroke
- `Color SelectedBoxStrokeColor { get/set }` — Selected stroke

---

## NoteStyle / NoteCustomStyle

Note display styles. Similar structure to MeasureStyle with additional symbol properties:
- `Color SymbolFillColor { get/set }` — Symbol fill
- `Color SymbolStrokeColor { get/set }` — Symbol stroke
- `Int32 SymbolSize { get/set }` — Symbol size
- `Color SymbolTextColor { get/set }` — Symbol text color
- `TextSizeType SymbolTextSize { get/set }` — Symbol text size

---

## FrameStyle / FramePosition / SectionStyle / SketchStyle

Style configuration classes for frame, section, and sketch display.

---

## Animation / AnimationKey

Animation data and key data classes for AnimationManager.

### Animation Properties
- `Int32 ID { get }` — Animation ID
- `String Title { get/set }` — Animation title

### AnimationKey Properties
- `Int32 ID { get }` — Key ID
- `Single Time { get }` — Key time
- `AnimationKeyType Type { get }` — Key type

---

## GroupItem / InstanceID / NewNodeItem

Utility data classes for grouping, instancing, and node creation.
