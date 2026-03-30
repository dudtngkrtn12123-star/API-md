## SelectionBoxManager (`VIZCore3DX.NET.Manager.SelectionBoxManager`)
Base: VIZCoreBase
SelectionBox Manager

### Properties
- `Boolean MouseSelectionMode { get/set }` -- Selection box mouse selection mode. Default: False
- `List<SelectionBox> Items { get }` -- List of selection boxes

### Events
- `SelectionBoxDragEventHandler OnSelectionBoxDragEvent` -- Pick and drag event
- `SelectionBoxSelectedEventHandler OnSelectionBoxSelectedEvent` -- Selection box selected event
- `SelectionBoxAddSelectionEventHandler OnSelectionBoxAddSelectionEvent` -- Select and add selection event
- `SelectionBoxDeselectedEventHandler OnSelectionBoxDeselectedEvent` -- Selection box deselected event
- `SelectionBoxDeletedEventHandler OnSelectionBoxDeletedEvent` -- Selection box deleted event
- `SelectionBoxClearedEventHandler OnSelectionBoxClearedEvent` -- Selection box cleared event
- `SelectionBoxDividedEventHandler OnSelectionBoxDividedEvent` -- Selection box divided event
- `SelectionBoxMergedEventHandler OnSelectionBoxMergedEvent` -- Selection box merged event
- `SelectionBoxResizedEventHandler OnSelectionboxResizedEvent` -- Selection box resized event
- `SelectionBoxGroupItemResizedEventHandler OnSelectionBoxGroupItemResizedEvent` -- Selection box group item resized event

### Methods
- `Int32 Add(Vertex3D min, Vertex3D max, Color face, Color line, String title)` -- Add a selection box by min/max points
- `Int32 Add(BoundBox3D boundBox, Color face, Color line, String title)` -- Add a selection box by bounding box
- `Void Delete(List<Int32> id)` -- Delete selection boxes by ID list
- `Void Clear()` -- Clear all selection boxes
- `SelectionBox GetItem(Int32 id)` -- Get selection box information by ID
- `Vertex3D GetCOG(Int32 id, BoundBoxSearchOption option)` -- Get center of gravity of objects in selection box
- `Void Select(Int32 id)` -- Set selection box as selected
- `Void Select(Boolean selection)` -- Select/deselect all selection boxes
- `Void Select(List<Int32> id, Boolean selection)` -- Select/deselect specific selection boxes
- `List<Int32> GetSelectedItems()` -- Get list of selected selection box IDs
- `Void SetSelectedFaceColor(Color color)` -- Set highlight face color when selection box is selected
- `Color GetSelectedFaceColor()` -- Get highlight face color when selection box is selected
- `Void SetSelectedLineColor(Color color)` -- Set highlight line color when selection box is selected
- `Color GetSelectedLineColor()` -- Get highlight line color when selection box is selected
- `Void Show(Boolean visible)` -- Show/hide all selection boxes
- `Void Show(Int32 id, Boolean visible)` -- Show/hide a specific selection box
- `Boolean GetVisible(Int32 id)` -- Get visibility state of a selection box
- `Void SetFaceColor(Int32 id, Color color)` -- Set face color of a specific selection box
- `Void SetLineColor(Int32 id, Color color)` -- Set line color of a specific selection box
- `Void SetColor(Int32 id, Color face, Color line)` -- Set face and line colors of a selection box
- `List<Int32> GetObject3DIndex(Int32 id, BoundBoxSearchOption option, Boolean visibleOnly)` -- Get object indices contained in a selection box
- `List<Node> GetObject3D(Int32 id, BoundBoxSearchOption option, Boolean includeNodePath)` -- Get objects contained in a selection box
- `Void SetSize(Int32 id, Single minX, Single minY, Single minZ, Single maxX, Single maxY, Single maxZ)` -- Resize selection box by coordinates
- `Void SetSize(Int32 id, Vertex3D min, Vertex3D max)` -- Resize selection box by min/max points
- `Void SetSize(Int32 id, BoundBox3D box)` -- Resize selection box by bounding box
- `Void Focus(Int32 id)` -- Set focus on a selection box
- `Int32 GetFocusedItem()` -- Get currently focused selection box ID
- `Void MoveCenterScreen(Boolean selectedOnly)` -- Move selection box(es) to screen center
- `Void SetLabel(Int32 id, String label)` -- Set selection box label
- `String GetLabel(Int32 id)` -- Get selection box label
- `Color GetFontColor(Int32 id)` -- Get label font color
- `Void SetFontColor(Int32 id, Color color)` -- Set label font color for a specific box
- `Void SetFontColor(Color color)` -- Set label font color for all boxes
- `SelectionBoxFontSize GetFontSize(Int32 id)` -- Get label font size
- `Void SetFontSize(Int32 id, SelectionBoxFontSize size)` -- Set label font size for a specific box
- `Void SetFontSize(SelectionBoxFontSize size)` -- Set label font size for all boxes
- `Void ShowLabel(Int32 id, Boolean visible)` -- Show/hide label for a specific box
- `Void ShowLabel(Boolean visible)` -- Show/hide labels for all boxes
- `Boolean GetLabelVisible(Int32 id)` -- Get label visibility state
- `Void EnableLabel(Boolean enable)` -- Enable/disable labels for all boxes
- `Void EnableLabel(Int32 id, Boolean enable)` -- Enable/disable label for a specific box
- `Boolean GetEnableLabel(Int32 id)` -- Get label enabled state
- `Void SetTitle(Int32 id, String title)` -- Set selection box title
- `Void EnableController(Boolean xAxis, Boolean yAxis, Boolean zAxis)` -- Enable/disable resize control per axis
- `SelectionBoxController GetControllerStatus()` -- Get resize controller axis status
- `Int32 HitTest(Int32 x, Int32 y)` -- Get selection box at screen coordinates (-1 if none)
- `Color GetTransparencyColor(Color color, Int32 transparency)` -- Get color with transparency applied
- `Boolean ExportVIZ(SelectionBox selectionBox, String path, Boolean keepStructure)` -- Export selection box region to VIZ file
- `Boolean ExportVIZ(SelectionBox selectionBox, String path, Boolean keepStructure, Boolean visibleOnly)` -- Export selection box region to VIZ file (visible only option)
- `Boolean ExportVIZ(Int32 id, String path, Boolean keepStructure)` -- Export selection box region to VIZ file by ID
- `Boolean ExportVIZ(Int32 id, String path, Boolean keepStructure, Boolean visibleOnly)` -- Export selection box region to VIZ file by ID (visible only option)
- `Boolean Ungroup()` -- Ungroup selection boxes
- `Boolean Grouping(List<Int32> id)` -- Group selection boxes
- `Boolean Grouping(List<Int32> id, Axis axis)` -- Group selection boxes along a specified axis
- `List<Int32> GetGroup()` -- Get grouped selection box IDs
- `Int32 Divide(Int32 id, Axis axis)` -- Divide a selection box along an axis
- `Boolean Merge(List<Int32> id)` -- Merge selection boxes into the first one
