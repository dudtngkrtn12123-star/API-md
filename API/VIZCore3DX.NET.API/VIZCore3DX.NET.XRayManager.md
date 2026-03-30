## XRayManager (`VIZCore3DX.NET.Manager.XRayManager`)
Base: VIZCoreBase
XRay Manager

### Properties
- `Int32 XRayModeColorAlpha { get/set }` -- X-Ray transparency level
- `Int32 AlphaLevel { get/set }` -- X-Ray alpha level
- `Boolean Enable { get/set }` -- Enable X-Ray mode
- `XRayColorTypes ColorType { get/set }` -- X-Ray mode selected object color type
- `SelectionObject3DTypes SelectionObject3DType { get/set }` -- Selectable object type (ALL, OPAQUE_OBJECT3D, TRANSPARENCY_OBJECT3D)
- `Boolean EdgeRendering { get/set }` -- Enable edge/outline rendering in X-Ray mode

### Methods
- `Void SetXRayMode(Boolean enable)` -- Set X-Ray mode
- `Void SetSelectionObject3DType()` -- Apply selectable object type setting
- `Void Select(List<Node> nodes, Boolean selection, Boolean pivot)` -- Set nodes as selected/deselected. pivot: set rotation pivot
- `List<Node> GetSelectedNode()` -- Get list of X-Ray selected nodes
- `Void Clear()` -- Clear selection state
