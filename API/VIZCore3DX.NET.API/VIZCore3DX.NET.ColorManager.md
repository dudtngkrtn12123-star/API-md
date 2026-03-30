## ColorManager (`VIZCore3DX.NET.Manager.ColorManager`)
Base: VIZCoreBase
Color Manager

### Events
- `CustomColorEventHandler OnColorChangedEvent` -- Event fired after object color change by user

### Methods
- `Color GetColor(Node node)` -- Get color of a node
- `Void SetColor(List<Node> nodes, Color color)` -- Set color of specified nodes
- `Void SetColorForSameNodeName(Dictionary<String, Color> dicColor, Boolean assemblyOnly, Boolean visibleOnly)` -- Set color for nodes with matching names
- `Void SetColor(Color color)` -- Set color of selected objects
- `Color GetColor()` -- Get color of selected objects
- `Boolean ChangeColorDialog()` -- Show color change dialog for selected objects
- `Boolean ChangeAlphaDialog()` -- Show alpha (transparency) change dialog for selected objects
- `Boolean ChangeTransparencyDialog()` -- Show transparency change dialog for selected objects
- `Dictionary<Int32, Int32> GetAlpha(List<(Int32, Int32)> entrys)` -- Get alpha values for specified entries
- `Dictionary<Int32, Int32> GetTransparency(List<(Int32, Int32)> entrys)` -- Get transparency values for specified entries
- `Int32 GetAlpha()` -- Get alpha of selected objects
- `Int32 GetTransparency()` -- Get transparency of selected objects
- `Void RestoreColor(List<Node> nodes)` -- Restore color of specified nodes to original
- `Void RestoreColor()` -- Restore color of selected objects to original
- `Void RestoreColorAll()` -- Restore all colors to original
- `Void Restore()` -- Restore color and transparency of selected objects
- `Void RestoreAll()` -- Restore all colors and transparency. If DefaultColor is set, applies that color
- `Void SetAlpha(List<Node> nodes, Int32 alpha)` -- Set alpha of specified nodes (0=transparent, 100=opaque)
- `Void SetTransparency(List<Node> nodes, Int32 transparency)` -- Set transparency of specified nodes (0%=opaque, 100%=transparent)
- `Void SetAlpha(Int32 alpha)` -- Set alpha of selected objects
- `Void SetTransparency(Int32 transparency)` -- Set transparency of selected objects
- `Void RestoreAlpha(List<Node> node)` -- Restore alpha of specified nodes
- `Void RestoreTransparency(List<Node> node)` -- Restore transparency of specified nodes
- `Void RestoreAlpha()` -- Restore alpha of selected objects
- `Void RestoreTransparency()` -- Restore transparency of selected objects
- `Void RestoreAlphaAll()` -- Restore all alpha values
- `Void RestoreTransparencyAll()` -- Restore all transparency values
- `Void SetColorAndAlpha(List<Node> nodes, Color color, Int32 alpha)` -- Set color and alpha of specified nodes
- `Void SetColorAndTransparency(List<Node> nodes, Color color, Int32 transparency)` -- Set color and transparency of specified nodes
- `Void SetVisibleObjectsColor(Color color)` -- Set color of all visible objects
- `Void SetVisibleObjectsAlpha(Int32 alpha)` -- Set alpha of all visible objects
- `Void SetVisibleObjectsTransparency(Int32 transparency)` -- Set transparency of all visible objects
- `Void SetVisibleObjectsColorAndAlpha(Color color, Int32 alpha)` -- Set color and alpha of all visible objects
- `Void SetVisibleObjectsColorAndTransparency(Color color, Int32 transparency)` -- Set color and transparency of all visible objects
- `Color GetTransparencyColor(Color color, Int32 transparency)` -- Get color with transparency applied
