## SectionManager (`VIZCore3DX.NET.Manager.SectionManager`)
Base: VIZCoreBase
Section Manager. Provides functionality for creating, managing, and manipulating sections (clipping planes) and section boxes in the 3D view. Supports section alignment, clipping modes, geometry properties, comments, node queries, VIZX export, styling, and plane rotation.

### Nested Types

#### Enum: SectionTypes
Section type.

| Value | Description |
|---|---|
| `SECTION` | Section |
| `SECTION_BOX` | Section Box |
| `SECTION_INBOX` | Section InBox |

#### Enum: AlignTypes
Section alignment type.

| Value | Description |
|---|---|
| `X_AXIS` | X Axis |
| `Y_AXIS` | Y Axis |
| `Z_AXIS` | Z Axis |
| `HORIZONTAL` | Horizontal |
| `VERTICAL` | Vertical |
| `CROSS` | Orthogonal (Cross) |
| `BETWEEN_TWO_POINTS` | Between two points |
| `THREE_POINTS` | Three points |
| `SURFACE` | Align to surface |
| `TWO_POINTS` | Two points |
| `FRAME` | Align to coordinate frame |
| `SELECT_POINT` | Move to selected point |

#### Enum: ClippingTypes
Section clipping type.

| Value | Description |
|---|---|
| `NONE` | No clipping |
| `ONE_WAY_CLIPPING` | One-way (single side) clipping |
| `BIDIRECTIONAL_CLIPPING` | Bidirectional (both sides) clipping |

#### Enum: HandleTypes
Section handle type.

| Value | Description |
|---|---|
| `NONE` | None |
| `MOVE_ROTATE` | Move/Rotate |
| `SCALE` | Scale (resize) |

#### Enum: OPENGL_EXPORT2D_CARLINE_COORD_TYPE
2D projection CarLine coordinate type.

| Value | Description |
|---|---|
| `SECCT_XYZ` | X/Y/Z |
| `SECCT_TLH` | T/L/H |
| `SECCT_TLBLWL` | TL/BL/WL |

#### Enum: OPENGL_EXPORT2D_CARLINE_SHAPE_TYPE
2D projection CarLine shape type.

| Value | Description |
|---|---|
| `SECST_ROUND` | Round |
| `SECST_TEXT` | Text |

#### Enum: OPENGL_EXPORT2D_ZERO_POINT_KIND
2D projection zero point type.

| Value | Description |
|---|---|
| `SEZPK_CROSSLINE` | Cross Line |

#### Enum: OPENGL_EXPORT2D_VIEW_POS
2D projection view position.

| Value | Description |
|---|---|
| `SEVP_TOP` | Top |
| `SEVP_BOTTOM` | Bottom |
| `SEVP_FRONT` | Front |
| `SEVP_BACK` | Back |
| `SEVP_LEFT` | Left |
| `SEVP_RIGHT` | Right |
| `SEVP_ISO` | ISO |
| `SEVP_ISO_0` | ISO 0 |
| `SEVP_ISO_1` | ISO 1 |
| `SEVP_CURRENT` | Current view |
| `SEVP_NONE` | None |

#### Enum: EventType
Section event types.

| Value | Description |
|---|---|
| `Created` | Created |
| `Deleted` | Deleted |
| `EnabledChanged` | Enabled changed |
| `ShowChanged` | Show changed |
| `SelectionChanged` | Selection changed |
| `Moved` | Moved |
| `Flipped` | Flipped |
| `DirectionChanged` | Plane direction changed |

#### Enum: HandleEventTypes
Handle event types.

| Value | Description |
|---|---|
| `ENABLE` | Enabled |
| `DISABLE` | Disabled |

### Events

| Event | Description |
|---|---|
| `OnSectionEvent` | Section update event (create, delete, clear, select, transform, resize) |
| `OnSectionHandleEvent` | Section handle event |
| `OnSectionBeforeAddEvent` | Before section creation event |
| `OnSectionAfterAddEvent` | After section creation event |

### Properties

| Property | Type | Description |
|---|---|---|
| `MoveSectionByFrameGrid` | `bool` | Move section by coordinate frame grid |
| `ShowSectionLine` | `bool` | Show section line |
| `ShowSectionPlane` | `bool` | Show section plane |
| `ShowSectionLineColor` | `bool` | Show single color for section line |
| `ShowSectionFill` | `bool` | Show section fill |
| `ShowSectionFillPlaneColor` | `bool` | Show single color for section fill plane |
| `SectionFillPlaneColor` | `Color` | Section fill plane single color |
| `EnableAsyncSectionGeomery` | `bool` | Enable async section line and fill calculation |
| `Sections` | | Section list |
| `Clipping` | | Clipping mode |
| `SelectedItem` | `Section` | Currently selected section |
| `EnableSectionPlaneRotationXY` | `bool` | Enable/disable section plane XY rotation |
| `EnableSectionPlaneRotationYZ` | `bool` | Enable/disable section plane YZ rotation |
| `EnableSectionPlaneRotationZX` | `bool` | Enable/disable section plane ZX rotation |

### Methods

| Method | Returns | Description |
|---|---|---|
| `Align(SectionDirection type)` | `void` | Align section by direction type |
| `Align(SectionPlaneDirectionType type)` | `void` | Align section by plane direction type |
| `FromID(int id)` | `SectionItem` | Get section by ID |
| `PlaneByFromID(int ID, int PlaneID)` | `SectionPlane` | Get section plane by section ID and plane ID |
| `Add()` | `SectionItem` | Add section. Automatically determines section direction based on current camera view and creates at scene center |
| `Add(bool partSection, Axis direction)` | `SectionItem` | Add section with part selection and direction |
| `Add(bool partSection, bool visibleOthers, Axis direction)` | `SectionItem` | Add section with part selection, other sections visibility, and direction |
| `AddBox(bool partSection, float margine)` | `SectionItem` | Add section box with part selection and margin |
| `AddBox(BoundBox3D boundBox)` | `SectionItem` | Add section box from bounding box |
| `AddInBox()` | `SectionItem` | Add InBox section |
| `AddInBox(BoundBox3D boundBox)` | `SectionItem` | Add InBox section from bounding box |
| `Select(int ID)` | `void` | Select section by ID |
| `Select(SectionItem section)` | `void` | Select section by item |
| `Select(int ID, int SubID)` | `void` | Select section plane by section ID and plane ID |
| `Deselect()` | `void` | Deselect all sections |
| `Delete()` | `void` | Delete selected section |
| `Delete(int id)` | `void` | Delete section by ID |
| `Delete(SectionItem section)` | `void` | Delete section by item |
| `Delete(List<SectionItem> list)` | `void` | Delete sections by list |
| `Delete(List<int> ID)` | `void` | Delete sections by ID list |
| `Clear()` | `void` | Delete all sections |
| `ShowAll(bool visible)` | `List<int>` | Show/hide all sections. Returns all section IDs |
| `Show(bool visible)` | `void` | Show/hide selected section |
| `Show(int id, bool visible)` | `void` | Show/hide section by ID |
| `Show(SectionItem section, bool visible)` | `void` | Show/hide section by item |
| `Show(List<int> ids, bool visible)` | `void` | Show/hide sections by ID list |
| `Show(List<SectionItem> sections, bool visible)` | `void` | Show/hide sections by item list |
| `EnableAll(bool enable)` | `void` | Enable/disable all sections |
| `Enable(bool enable)` | `void` | Enable/disable selected section |
| `Enable(int id, bool enable)` | `void` | Enable/disable section by ID |
| `Enable(SectionItem section, bool enable)` | `void` | Enable/disable section by item |
| `Enable(List<int> ids, bool enable)` | `void` | Enable/disable sections by ID list |
| `Enable(List<SectionItem> sections, bool enable)` | `void` | Enable/disable sections by item list |
| `SetClipping(SectionItem section, ClippingTypes clipMode)` | `bool` | Set clipping mode for a section |
| `SetClipping(ClippingTypes clipMode)` | `bool` | Set clipping mode for selected section |
| `GetClipping(out ClippingTypes clipping)` | `bool` | Get current clipping mode |
| `GetClipping(SectionItem section, out ClippingTypes clipping)` | `bool` | Get clipping mode for a section |
| `GetDirection(int id, int subId)` | `int` | Get section direction. Returns 0(X+), 1(X-), 2(Y+), 3(Y-), 4(Z+), 5(Z-), 6(arbitrary rotation) |
| `InvertDirection()` | `void` | Invert section direction |
| `ShowHandle(HandleTypes type, bool enable)` | `void` | Enable/disable section box handle |
| `SetBoxSize(int id, Vertex3D center)` | `void` | Set section box size by center point |
| `SetBoxSize(int id, Vertex3D min, Vertex3D max)` | `void` | Set section box size by min/max points |
| `SetBoxSize(int id, BoundBox3D boundBox)` | `void` | Set section box size by bounding box |
| `SetBoxPlaneSize(int id, SectionPlanePositionType type, float position)` | `void` | Set box plane position |
| `SetCenter(int id, int subId, float x, float y, float z)` | `void` | Set section plane center by coordinates |
| `SetCenter(int id, int subId, Vertex3D position)` | `void` | Set section plane center by vertex |
| `GetCenter(int id, int subId)` | `Vertex3D` | Get section plane center position |
| `GetAxisRatePosition(int id, int subId, int axis)` | `float` | Get section position rate. Axis: 0(X), 1(Y), 2(Z), 3(Normal) |
| `GetIndex(int id)` | `int` | Get section index by ID. Returns -1 if not found |
| `IsClipedPosition(float x, float y, float z)` | `bool` | Check if position is within clipping area |
| `IsClipedPosition(Vertex3D position)` | `bool` | Check if position is within clipping area |
| `GetGeometryProperty()` | `SectionGeometryProperty` | Get section geometry property (area, volume) |
| `GetGeometryProperty(bool visibleOnly, bool areaOnly)` | `SectionGeometryProperty` | Get section geometry property with visibility and area-only options |
| `SetMultiSectionListAxisRatePosition(int id, short subId, int axisIndex, float position)` | `void` | Set section position rate. axisIndex: X(0), Y(1), Z(2), Normal(3) |
| `UpdateSectionName(int id, int subID, string strSectionName)` | `void` | Set section name/title |
| `GetComments(int id, int subid)` | `List<SectionCommetItem>` | Get comments for a section |
| `GetCommentCount(int id, int subid)` | `int` | Get comment count for a section |
| `AddComment(int id, int subid, string title, string comments, string author)` | `int` | Add comment to a section. Returns comment ID |
| `DeleteComment(int id, int subid, int commentId)` | `void` | Delete a comment |
| `ClearComment(int id, int subid)` | `void` | Delete all comments for a section |
| `GetSectionNode(int id, int subid)` | `List<Node>` | Get model nodes clipped by section |
| `GetSectionNode(int id, int subid, SectionAreaKind kind)` | `List<Node>` | Get model nodes by section area (Outside, Clipping, Inside) |
| `GetSectionNode(int id, int subid, SectionAreaKind kind, bool visibleOnly)` | `List<Node>` | Get model nodes by section area with visibility option |
| `GetSectionNode(int id, int subid, SectionAreaKind kind, bool visibleOnly, bool includeNodePath)` | `List<Node>` | Get model nodes by section area with node path option |
| `GetNormal(int id, int subid)` | `Vertex3D` | Get section normal direction |
| `GetClippedEdge(int id, int subid)` | `SectionPlaneEdgeCollection` | Get clipped section line edges |
| `ExportVIZX(SectionItem section, string path, bool keepStructure)` | `bool` | Export section box area model to VIZX file |
| `ExportVIZX(SectionItem section, string path, bool keepStructure, bool visibleOnly)` | `bool` | Export section box area model to VIZX file with visibility option |
| `ExportVIZX(int id, string path, bool keepStructure)` | `bool` | Export section box area model to VIZX file by ID |
| `ExportVIZX(int id, string path, bool keepStructure, bool visibleOnly)` | `bool` | Export section box area model to VIZX file by ID with visibility option |
| `EnableSectionPlaneRotation(bool enable)` | `void` | Enable/disable section plane rotation |
| `EnableSectionPlaneRotation(bool xy, bool yz, bool zx)` | `void` | Enable/disable section plane rotation per axis |
| `GetSectionControl()` | | Get section control |
| `ShowSectionDialog()` | `void` | Show section dialog |
| `GetStyle()` | `SectionStyle` | Get default section style |
| `SetStyle(SectionStyle style)` | `void` | Set default section style |
