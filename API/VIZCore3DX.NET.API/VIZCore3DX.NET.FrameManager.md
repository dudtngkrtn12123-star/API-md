## FrameManager (`VIZCore3DX.NET.Manager.FrameManager`)
Base: VIZCoreBase
Frame Manager -- Manages coordinate frame (ship grid) display and operations

### Properties
- `String Filter { get/set }` -- Filter string
- `Boolean Visible { get/set }` -- Frame visibility
- `Boolean ShowNumber { get/set }` -- Show frame numbers
- `Boolean ShowNumberAllStep { get/set }` -- Show all frame numbers (auto-hide disabled). Default: False; when False, frame numbers are partially displayed based on screen ratio
- `Boolean BringToFront { get/set }` -- Display coordinate system in front of model
- `Boolean HasFrame { get }` -- Whether a frame is loaded
- `Boolean ShowOddNumber { get/set }` -- Show odd-numbered frames
- `Boolean ShowEvenNumber { get/set }` -- Show even-numbered frames
- `Boolean AutoFitSectionBox { get/set }` -- Auto-fit to section box
- `Boolean Resizable { get/set }` -- Enable resizing. Requires ShowCustomSize to be enabled first
- `Boolean ShowCustomSize { get/set }` -- Display at custom size. Set Resizable=True to enable resize handles
- `String XAxisFramePositionPrefix { get/set }` -- X-axis coordinate position prefix
- `String YAxisFramePositionPrefix { get/set }` -- Y-axis coordinate position prefix
- `String ZAxisFramePositionPrefix { get/set }` -- Z-axis coordinate position prefix
- `String XAxisFrameIDPrefix { get/set }` -- X-axis coordinate ID prefix
- `String YAxisFrameIDPrefix { get/set }` -- Y-axis coordinate ID prefix
- `String ZAxisFrameIDPrefix { get/set }` -- Z-axis coordinate ID prefix
- `FrameGridSpace GridSpace { get/set }` -- Grid area
- `FrameGridSpaceMode GridSpaceMode { get/set }` -- Grid area mode

### Methods
- `Boolean Open(String file)` -- Open a Frame (SHIP GRID) file
- `Boolean OpenUri(String uri)` -- Open a Frame (SHIP GRID) from URI
- `Boolean OpenStream(Byte[] stream)` -- Open a Frame (SHIP GRID) from stream data
- `Boolean ExportXml(String path)` -- Export frame data to XML
- `Boolean ExportJson(String path)` -- Export frame data to JSON
- `Boolean ExportXmlDialog()` -- Show export XML dialog
- `Boolean ExportJsonDialog()` -- Show export JSON dialog
- `Boolean OpenFileDialog()` -- Show open file dialog
- `FramePosition GetPosition(Axis axis, String keyword)` -- Get position of a frame coordinate (e.g. "FR20+100")
- `FramePosition GetPosition(Axis axis, String label, Int32 gridId, Single offset)` -- Get position by axis, label, grid ID, and offset
- `String GetSnapString(Axis axis, Int32 point)` -- Get frame coordinate string (e.g. "FR23+100") for a position
- `FrameItem GetSnap(Axis axis, Int32 point)` -- Get frame item for a position
- `Dictionary<Axis, FrameItem> GetFrame(Vertex3D point)` -- Get frame information for a 3D coordinate
- `List<FrameGridItem> GetGridItems(Axis axis)` -- Get grid items for a specified axis
- `Void BeginUpdate()` -- Begin frame creation via API
- `Boolean EndUpdate()` -- End frame creation process
- `Boolean AddGridLine(Axis axis, Int32 gridId, Single offset)` -- Add a grid line to the frame. Must call BeginUpdate first
- `Boolean UpdateGridAxisName(Axis axis, String label)` -- Update grid axis display name
- `String GetFilePathFromVIZXML()` -- Get Frame file path defined in VIZXML
- `Boolean GetVisibleFlagFromVIZXML()` -- Get Frame visibility flag defined in VIZXML
- `String GetFilePath()` -- Get currently loaded Frame file path
- `Void Clear()` -- Clear/reset frame data
- `Void ReDraw()` -- Redraw the frame
- `FrameStyle GetStyle()` -- Get default frame style
