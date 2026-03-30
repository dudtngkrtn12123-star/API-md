## PlasticManager (`VIZCore3DX.NET.Manager.PlasticManager`)
Base: VIZCoreBase
Plastic Manager

### Properties
- `Int32 PlasticModeColorAlpha { get/set }` -- Plastic mode color alpha
- `Boolean Enable { get/set }` -- Enable Plastic mode
- `XRayColorTypes ColorType { get/set }` -- Selected object color type in Plastic mode
- `SelectionObject3DTypes SelectionObject3DType { get/set }` -- Selectable object type (ALL, OPAQUE_OBJECT3D, TRANSPARENCY_OBJECT3D)

### Methods
- `Void Select(List<Node> nodes, Boolean selection, Boolean pivot)` -- Set nodes as selected/deselected. pivot: set rotation pivot
- `List<Node> GetSelectedNode()` -- Get list of selected nodes
- `Void Clear()` -- Clear selection state
- `Void SetPlasticMode(Boolean enable)` -- Set Plastic mode
