# Key Enums (`VIZCore3DX.NET.Data` / `VIZCore3DX.NET` / `VIZCore3DX.NET.Manager`)

---

## NodeKind (`VIZCore3DX.NET.Data.NodeKind`)
- `UNKNOWN = 0`
- `ASSEMBLY = 1`
- `PART = 2`
- `BODY = 3`
- `BODYSET = 4`

## NodeFilterKind (`VIZCore3DX.NET.Data.NodeFilterKind`)
- `ASSEMBLY = 0`
- `PART = 1`
- `BODY = 2`
- `ALL = 3`

## NodeSelectionType (`VIZCore3DX.NET.Data.NodeSelectionType`)
- `Unselected = 0`
- `DirectSelected = 1`
- `IndirectSelected = 2`
- `FixedSelected = 3`

## Object3DKind (`VIZCore3DX.NET.Data.Object3DKind`)
- `ALL = 0`
- `SELECTED = 1`
- `UNSELECTED = 2`
- `VISIBLE = 3`
- `HIDDEN = 4`

## Object3dFilter (`VIZCore3DX.NET.Data.Object3dFilter`)
- `ROOT = 0`
- `FILE = 1`
- `ALL = 2`
- `PART = 3`
- `SELECTED_TOP = 4`
- `SELECTED_ALL = 5`
- `VISIBLE_PART = 8`
- `HIDDEN_NODE = 9`
- `SELECTED_PART = 10`
- `ASSEMBLY = 13`
- `ALL_INCLUDE_BODY = 14`
- `VISIBLE_BODY = 15`

## Object3dSelectionModes (`VIZCore3DX.NET.Data.Object3dSelectionModes`)
- `SELECT_ALL = 0`
- `DESELECT_ALL = 1`
- `INVERT_SELECTION = 2`

## Axis (`VIZCore3DX.NET.Data.Axis`)
- `X = 0`
- `Y = 1`
- `Z = 2`

## RenderModes (`VIZCore3DX.NET.Data.RenderModes`)
- `WIRE = 0`
- `FLAT = 1`
- `SMOOTH = 2`
- `EDGE = 3`
- `SMOOTH_EDGE = 4`
- `HIDDEN_LINE_REMOVAL = 5`
- `DASH_LINE = 6`

## Projections (`VIZCore3DX.NET.Data.Projections`)
- `Perspective = 0`
- `Orthographic = 1`

## CameraDirection (`VIZCore3DX.NET.Data.CameraDirection`)
- `ISO_PLUS = 0`
- `ISO_MINUS = 1`
- `X_PLUS = 2`
- `X_MINUS = 3`
- `Y_PLUS = 4`
- `Y_MINUS = 5`
- `Z_PLUS = 6`
- `Z_MINUS = 7`

## NavigationModes (`VIZCore3DX.NET.Data.NavigationModes`)
- `PAN = 0`
- `ROTATE = 1`
- `ORBIT = 2`
- `WALK = 3`
- `FLIGHT = 4`

## NoteKind (`VIZCore3DX.NET.Data.NoteKind`)
- `SURFACE = 0`
- `THREE_D = 1`
- `TWO_D = 2`

## NoteType (`VIZCore3DX.NET.Data.NoteType`)
- `SURFACE = 0`
- `THREE_D = 1`
- `TWO_D = 2`

## MeasureKind (`VIZCore3DX.NET.Data.MeasureKind`)
- `BASIC_POSITION = 0`
- `BASIC_DISTANCE = 1`
- `BASIC_ANGLE = 2`
- `MEASURE = 3`
- `DISTANCE = 4`
- `DISTANCE_POINT_TO_MULTIPOINT = 5`
- `DISTANCE_POINT_TO_POINT_BY_CUSTOM_LINE_AXIS = 6`
- `DISTANCE_PARALLEL_PLANE = 7`
- `DISTANCE_MINIMUM = 8`
- `DISTANCE_BOP = 9`
- `DISTANCE_AXIAL_DIRECTION_XYZ = 10`
- `DISTANCE_AXIAL_DIRECTION_X = 11`
- `DISTANCE_AXIAL_DIRECTION_Y = 12`
- `DISTANCE_AXIAL_DIRECTION_Z = 13`
- `DISTANCE_CONTINUOUS = 14`
- `DISTANCE_CONTINUOUS_AXIAL_DIRECTION_X = 15`
- `DISTANCE_CONTINUOUS_AXIAL_DIRECTION_Y = 16`
- `DISTANCE_CONTINUOUSAXIAL_DIRECTION_Z = 17`
- `AREA = 18`
- `ANGLE = 19`
- `INTERSECTION_OF_LINE_AND_PLANE = 20`
- `CYLINDER_CYLINDER_AXIS_CROSS_POINT = 21`
- `BOUNDBOX = 22`
- `BOUNDBOX_BY_PLANE = 23`
- `SPHERE_CENTER = 24`
- `SPHERE_RADIUS = 25`
- `DISTANCE_COP = 26`
- `CIRCLE_3POINT_RADIUS = 27`
- `CIRCLE_CYLINDER_RADIUS = 28`

## AngleFormat (`VIZCore3DX.NET.Data.AngleFormat`)
- `Degree = 0`
- `Radian = 1`

## Products (`VIZCore3DX.NET.Data.Products`)
- `AUTO = 0`
- `VIZCORE3DX_NET = 69`
- `VIZZARDX = 70`

## LicenseResults (`VIZCore3DX.NET.Data.LicenseResults`)
- `NONE = 0`
- `SUCCESS = 1`
- `UNDEFINED_HOST_PRODUCT = 2`
- `NETWORK_DOWN = 3`
- `UNAUTHORIZED_PRODUCT = 4`
- `EXPIRATION = 5`
- `THROW_EXCEPTION = 6`
- `INVALID_LICENSE_TYPE = 7`
- `AVAILABLE_QUANTITY_EXCEEDS = 8`
- `WRONG_LICENSECODE = 9`
- `WRONG_PRODUCTCODE = 10`
- `WRONG_FILE = 11`
- `UNAUTHORIZED_HARDWARE = 12`
- `WRONG_SERVER_PORT = 13`
- `WRONG_SERVER_IP = 14`
- `LICENSE_SERVER_FULL = 15`
- `LICENSE_SERVER_DOWN = 16`
- `FILE_NOT_FOUND = 17`
- `UNAUTHORIZED_HOST_PRODUCT = 18`
- `NULL_SERVER_IP = 19`
- `NULL_SERVER_PORT = 20`
- `NULL_LICENSE_CODE = 21`
- `NULL_MACADDRESS = 22`
- `NULL_LICENSE_FILE = 23`
- `WRONG_PC_DATE = 24`

## LicenseMethods (`VIZCore3DX.NET.Data.LicenseMethods`)
- `NONE = 0`
- `FILE = 1`
- `SERVER = 2`
- `CODE = 3`

## ModelProgressModes (`VIZCore3DX.NET.Data.ModelProgressModes`)
- `READ = 0`
- `WRITE = 1`
- `MERGE = 2`

## BackgroundImage (`VIZCore3DX.NET.BackgroundImage`)
- `VIZZARD = 0`
- `HHI = 30`
- `HSHI = 31`
- `CUSTOM = -1`

## MouseControls (`VIZCore3DX.NET.MouseControls`)
- `NONE = 0`
- `Wheel = 1`
- `Down_Left = 2`
- `Down_Right = 4`
- `Down_Middle = 8`
- `Up_Left = 16`
- `Up_Right = 32`
- `Up_Middle = 64`
- `DoubleClick_Left = 128`
- `DoubleClick_Right = 256`
- `DoubleClick_Middle = 512`
- `Move = 1024`

## LanguageKind (`VIZCore3DX.NET.Manager.LanguageKind`)
- `UNKNOWN = 0`
- `KOREAN = 1`
- `ENGLISH = 2`
- `CHINESE = 3`
- `JAPANESE = 4`
