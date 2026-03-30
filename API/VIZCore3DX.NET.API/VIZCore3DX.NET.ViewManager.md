## ViewManager (`VIZCore3DX.NET.Manager.ViewManager`)
View Manager. Controls camera, rendering, selection, capture, coordinate conversion, background, lighting, and other 3D view operations.

### Events

| Event | Description |
|---|---|
| `OnViewContextMenuOpeningEvent` | View context menu opening event |
| `OnViewPreSelectLabelEvent` | View pre-select label event |
| `OnViewDragDrop` | View drag-drop event |
| `OnViewDragEnter` | View drag enter event |
| `OnViewDragOver` | View drag over event |
| `OnViewDragLeave` | View drag leave event |
| `OnViewDefaultMouseDownEvent` | View default (user control) mouse down event |
| `OnViewDefaultMouseUpEvent` | View default (user control) mouse up event |
| `OnViewDefaultMouseMoveEvent` | View default (user control) mouse move event |
| `OnViewDefaultMouseWheelEvent` | View default (user control) mouse wheel event |
| `OnViewDefaultMouseDoubleClickEvent` | View default (user control) mouse double-click event |
| `OnViewMouseDoubleClickEvent` | View mouse double-click event |
| `OnCameraStateChangedEvent` | View camera changed event |
| `OnViewToolbarViewChangingEvent` | View toolbar view changing event (before toolbar action) |
| `OnViewToolbarViewChangedEvent` | View toolbar view changed event (after toolbar action) |

### Fields

| Field | Description |
|---|---|
| `ContextMenu` | View context menu |

### Properties

| Property | Type | Description |
|---|---|---|
| `ModelShader` | | Model shader |
| `PhongShading` | | Phong shading |
| `EnvironmentLight` | | Environment light |
| `FloorShadow` | | Floor shadow |
| `PlaneReflection` | | Plane reflection |
| `ShadingEffect` | | Shading effect |
| `Ssao` | | SSAO (Screen Space Ambient Occlusion) |
| `SilhouetteEdge` | | Silhouette edge |
| `RealtimeShadow` | | Realtime shadow |
| `AntiAliasing` | | Anti-aliasing |
| `Handle` | | View handle |
| `Handler` | | View handler |
| `XRay` | | XRay management |
| `Plastic` | | Plastic management |
| `Transparent` | | Transparent management |
| `VertexColor` | | Vertex color management |
| `Message` | | Message management |
| `MarineAxis` | | Marine axis management |
| `MiniView` | | Mini view management |
| `Preview` | | Preview management |
| `Watermark` | | Watermark management |
| `MouseBasedObjectMove` | | Mouse-based object move management |
| `KeyboardBasedTransform` | | Keyboard arrow key-based selected object move/rotate management |
| `ModelComparison` | | Model comparison view mode management |
| `Toolbar` | | Toolbar management |
| `PreSelect` | | Pre-select option (highlight, label, font) |
| `Ocean` | | Ocean view management |
| `Sky` | | Sky view management |
| `ScreenAxisRotation` | | Screen axis rotation management |
| `Navigation` | | Navigation mode (Pan, Rotate, Orbit, Walk, Fly) |
| `SelectionObject3DType` | `SelectionObject3DTypes` | Selectable object type (ALL, OPAQUE_OBJECT3D, TRANSPARENCY_OBJECT3D) |
| `SelectionMode` | | Object selection type: shading (color), boundary selection (object), boundary selection (all) |
| `SelectionColor` | `Color` | Object selection highlight color |
| `SelectionOutlineEnabled` | `bool` | Selection outline enabled |
| `SelectionOutlineColor` | `Color` | Selection outline color |
| `OverrideColorModeSelectionColor` | `Color` | Selection color in global color override mode |
| `SelectionBoxFillColor` | `Color` | Selection box fill color |
| `SelectionBoxStrokeColor` | `Color` | Selection box border color |
| `SelectionBoxStrokePattern` | | Selection box line pattern |
| `SelectionBoxStrokeThickness` | | Selection box line thickness |
| `ZoomBoxFillColor` | `Color` | Zoom box fill color |
| `ZoomBoxStrokeColor` | `Color` | Zoom box line color |
| `ZoomBoxStrokePattern` | | Zoom box line pattern |
| `ZoomBoxStrokeThickness` | | Zoom box line thickness |
| `Projection` | `Projections` | Projection: Orthographic or Perspective |
| `RotationAngle` | `float` | Screen/axis rotation angle |
| `RotationAxis` | | Reference axis for axis-based rotation |
| `ZoomRatio` | `float` | Zoom in/out ratio |
| `EnableAnimation` | `bool` | Enable/disable animation |
| `EnableLeafAssemblySelection` | `bool` | Enable/disable leaf assembly selection |
| `EnableAutoFit` | `bool` | Enable/disable auto fit to view |
| `EnableInertiaRotate` | `bool` | Enable/disable continuous rotation mode |
| `EnableSelection` | `bool` | Enable/disable object selection |
| `EnableSelectionMouseRButtonUp` | `bool` | Enable/disable object selection by right mouse button. Default True |
| `FOV` | `float` | Perspective field of view (45~74) |
| `InitialCameraBoundBox` | `BoundBox3D` | Initial camera position bounding box |
| `EnableInitialCamera` | `bool` | Enable initial camera position |
| `BackgroundMode` | | Background type |
| `BackgroundColorCount` | `int` | Background color count |
| `BackgroundColor1` | `Color` | Background color 1 |
| `BackgroundColor2` | `Color` | Background color 2 |
| `BackgroundColor3` | `Color` | Background color 3 |
| `GradientPosition1` | `float` | Gradient position 1 |
| `GradientPosition2` | `float` | Gradient position 2 |
| `GradientPosition3` | `float` | Gradient position 3 |
| `GradientVectorX` | `float` | Linear gradient vector X |
| `GradientVectorY` | `float` | Linear gradient vector Y |
| `LightDirection` | `Vector3D` | Light direction (+X=left, -X=right, +Y=up, -Y=down, +Z=front, -Z=back) |
| `AmbientColor` | `Color` | Ambient color |
| `DiffuseLightColor` | `Color` | Diffuse light color |
| `Shininess` | `float` | Shininess (0~100) |
| `SpecularGamma` | `float` | Shader specular intensity (0~100) |
| `EdgeWidthRatio` | `float` | Edge width ratio (0~100) |
| `SilhouetteEdgeColor` | `Color` | Silhouette edge color and transparency |
| `EnableHardwareAcceleration` | `bool` | Enable hardware acceleration |
| `EnableDoubleClickFocusAndFit` | `bool` | Enable double-click focus and fit to selected model |
| `EnableDoubleClick` | `bool` | Enable/disable mouse double-click |
| `EnableParentSelection` | `bool` | Enable parent selection on re-selection of selected object |
| `Size` | `Size` | 3D view area size |
| `ViewContainerHandle` | | View container handle |
| `WireBoxRenderMode` | `bool` | Show WireBox during rotate/pan. Default False |
| `WireBoxRenderModeLineWidth` | | WireBox line width |
| `WireBoxRenderModeLineColor` | `Color` | WireBox line color |
| `EnableBoxSelectionFrontObjectOnly` | `bool` | Box selection selects only the front (closest to camera) object |
| `SelectSpatialPosition` | `Vertex3D` | Selected 3D position |
| `SelectSpatialSpace` | `BoundBox3D` | Selected 3D space |
| `SelectNormalVector` | `Vector3D` | Selected normal vector |

### Methods

| Method | Returns | Description |
|---|---|---|
| `SetSelectionObject3DType()` | `void` | Set XRay/Plastic/Transparent object selection type |
| `SetContextMenu(ViewContextMenuKind kind, ContextMenuStrip contextMenu)` | `void` | Set view context menu |
| `GetContextMenu(ViewContextMenuKind kind)` | `ContextMenuStrip` | Get view context menu |
| `EnableModelShaderEffect()` | `void` | Enable model shader |
| `EnableRenderShaderEffect()` | `void` | Enable render shader effect |
| `SetRenderMode(RenderModes mode)` | `void` | Set rendering mode |
| `GetRenderMode()` | `RenderModes` | Get rendering mode |
| `SetDefaultView(BoundBox3D box)` | `void` | Set initial camera position |
| `ResetView()` | `void` | Reset to initial view position |
| `FitToView()` | `void` | Fit current model to view |
| `FitToView(Vertex3D pivot)` | `void` | Fit model to view and set pivot at specified coordinate |
| `FitToView(float margin, float screenMargin)` | `void` | Fit model with margin settings |
| `FitToView(bool render, bool resetMouseState, float margin, float screenMargin)` | `void` | Fit model with margin and refresh options |
| `MoveCenterToObject3d()` | `void` | Move center to object |
| `FlyToObject3d(float zoomRatio)` | `void` | Fly to selected object |
| `FlyToObject3d(List<Node> nodes, float zoomRatio)` | `void` | Fly to specified nodes |
| `FlyToObject3d(List<(int, int)> entrys, float zoomRatio)` | `void` | Fly to specified node ID/Index entries |
| `BoxZoom()` | `void` | Box zoom |
| `BoxZoom(Vector2 v1, Vector2 v2, TimeSpan timeSpan)` | `void` | Box zoom with screen coordinates and animation time |
| `BoxZoom(int x1, int y1, int x2, int y2, TimeSpan timeSpan)` | `void` | Box zoom with integer screen coordinates |
| `ZoomIn()` | `void` | Zoom in |
| `ZoomOut()` | `void` | Zoom out |
| `MoveCamera(CameraDirection camera)` | `void` | Move camera to preset direction |
| `MoveCamera(float x, float y, float z)` | `void` | Move camera to center on specified position |
| `MoveCamera(Vertex3D point)` | `void` | Move camera to center on specified point |
| `MoveCamera(float x, float y, float z, float distance, bool resetView)` | `void` | Move camera to position with distance (resetView: True=ISO+, False=As-Is) |
| `MoveCamera(Vertex3D point, float distance, bool resetView)` | `void` | Move camera to point with distance |
| `MoveCamera(Directions xAxis, Directions yAxis, Directions zAxis)` | `void` | Move camera ISO direction |
| `GetCameraData()` | `CameraData` | Get current camera data |
| `SetCameraData(float[] matrix, float scale)` | `void` | Set camera data from matrix and scale |
| `SetCameraData(CameraData camera)` | `void` | Set camera data |
| `SetCameraData(CameraData camera, TimeSpan timeSpan)` | `void` | Set camera data with animation |
| `GetCameraEyePosition()` | `Vertex3D` | Get perspective camera eye position |
| `RotateCamera(ShipbuildingCameraDirection camera)` | `void` | Rotate camera (shipbuilding direction) |
| `RotateCamera(AxisDirection axis, float degree)` | `void` | Rotate camera by screen axis |
| `RotateCameraByAxis(Axis axis, Directions dir, float degree)` | `void` | Rotate camera by axis |
| `RotateCameraByAxis(float degreeX, float degreeY, float degreeZ)` | `void` | Rotate camera by axis (X/Y/Z degrees) |
| `RotateCameraByAxis(BaseAxis baseAxis, Axis axis, Directions dir, float degree)` | `void` | Rotate camera by axis with base coordinate system |
| `RotateCameraByScreenAxis(float degreeX, float degreeY, float degreeZ)` | `void` | Rotate camera by screen axis (X/Y/Z degrees) |
| `DegreesToRadians(float degree)` | `float` | Convert degrees to radians |
| `RadiansToDegrees(float radian)` | `float` | Convert radians to degrees |
| `CaptureImageToClipboard()` | `void` | Copy view area to clipboard |
| `CaptureImageToClipboard(int x, int y, int width, int height)` | `void` | Copy specified area to clipboard |
| `CaptureImageToClipboard(Rectangle rectangle)` | `void` | Copy rectangle area to clipboard |
| `CaptureImageToClipboard(Point start, Point end)` | `void` | Copy area between two points to clipboard |
| `CaptureImage()` | `Image` | Capture current view as image |
| `CaptureImage(int x, int y, int width, int height)` | `Image` | Capture specified area as image |
| `CaptureImage(Rectangle rectangle)` | `Image` | Capture rectangle area as image |
| `CaptureImage(Point start, Point end)` | `Image` | Capture area between two points as image |
| `SetPivotPosition()` | `void` | Set pivot position to last mouse position |
| `SetPivotPosition(int x, int y)` | `void` | Set pivot position by mouse X, Y |
| `SetPivotPosition(float x, float y, float z)` | `void` | Set pivot position by world X, Y, Z |
| `SetPivotPosition(Vertex3D pt)` | `void` | Set pivot position by world coordinate |
| `SetPivotPostionBySelectedNodeCenter()` | `void` | Set pivot to selected model center |
| `SetRotateCameraByPoint(float degreeX, float degreeY, float degreeZ, float x, float y, float z)` | `void` | Rotate camera around arbitrary point |
| `SetRotateCameraByPivot(float degreeX, float degreeY)` | `void` | Rotate camera around pivot |
| `SelectByScreenPosition(int screenX, int screenY, out float x, out float y, out float z)` | `bool` | Select model by screen position, returns world coordinates |
| `BeginBackgroundRenderingMode(int width, int height)` | `void` | Begin off-screen (memory) rendering mode |
| `EndBackgroundRenderingMode()` | `void` | End off-screen rendering mode |
| `GetBackgroundRenderingImage()` | `Image` | Get off-screen rendered image |
| `CommandOut()` | `void` | Cancel previous command |
| `Ghost()` | `void` | Ghost mode - temporarily make model transparent |
| `Get2DProjectionVertex(int scale, bool vertexAll, int vertexHVDirNum, int imageWidth, int imageHeight, bool enableCoordinateCorrection)` | | Extract model outline shape points |
| `ShowEdge(bool visible)` | `void` | Show/hide edge information of selected object |
| `GetCameraViewAxis()` | | Get camera direction |
| `GetCameraAxis()` | | Get camera local axis directions (0=X, 1=Y, 2=Z) |
| `HitTest(int x, int y)` | `int` | Hit test at screen X, Y. Returns object index or -1 |
| `PointToViewClient(int x, int y)` | `Point` | Convert screen coordinates to 3D viewer area coordinates |
| `PointToViewClient(Point point)` | `Point` | Convert screen point to 3D viewer area coordinates |
| `SetCameraPosAndDirection(bool useCameraDirection, Vector3D cameraDirection, Vector3D cameraUpVector, bool fitCameraByNodes, int[] index, float zoomRatio)` | `void` | Set camera direction and distance for specified objects |
| `SetCameraRotateUpVector(Vector3D vector)` | `void` | Set camera fixed axis (e.g., Z-axis lock: 0, 0, 1) |
| `SetCameraRotateUpVector(float x, float y, float z)` | `void` | Set camera fixed axis by X, Y, Z |
| `GetImage(List<int> index, int width, int height)` | `Image` | Get image of specified objects |
| `GetImage(int width, int height)` | `Image` | Get image of selected objects |
| `WorldToScreen(float x, float y, float z)` | `Point` | Convert 3D world coordinates to 2D screen coordinates |
| `WorldToScreen(Vertex3D world)` | `Point` | Convert 3D world vertex to 2D screen coordinates |
| `ScreenToWorld(float x, float y, float z)` | `Vertex3D` | Convert 2D screen coordinates to 3D world coordinates |
| `ScreenToWorld(Vertex3D screen)` | `Vertex3D` | Convert 3D screen vertex to world coordinates |
| `GetPickedSurfaceNormalVector(int x, int y)` | `PickedSurfaceData` | Get surface normal vector at picked screen position |
| `GetSurfaceNormalVector(Vertex3D v)` | `Vector3D` | Get surface normal vector at 3D position |
| `GetPickedSurfaceNormalVector(Point point)` | `PickedSurfaceData` | Get surface normal vector at picked point |
| `ShowObjectsSilhouetteEdge(List<Node> node, Color color)` | `void` | Set silhouette edge color for specified nodes |
| `ShowObjectsSilhouetteEdge(List<int> node, Color color)` | `void` | Set silhouette edge color for specified node indices |
| `ClearObjectsSilhouetteEdge(List<Node> node)` | `void` | Clear silhouette edge for specified nodes |
| `ClearObjectsSilhouetteEdge(List<int> node)` | `void` | Clear silhouette edge for specified node indices |
| `ClearObjectsSilhouetteEdge()` | `void` | Clear all silhouette edge effects (slow; use per-object version when possible) |
| `SetMouseInputPreset(int preset)` | `void` | Set mouse input preset |
| `SetMouseInputPreset(MouseInputPreset preset)` | `void` | Set mouse input preset |
| `GetMouseInputPreset()` | `MouseInputPreset` | Get current mouse input preset |
| `ShowExportTopViewImageDialog()` | `void` | [BETA] Show export top view image dialog |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind)` | `List<Node>` | Get objects in view screen area |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind)` | `List<Node>` | Get objects in specified screen area |
| `FromScreen(bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | `List<Node>` | Get objects in view area with internal objects filter |
| `FromScreen(int x1, int y1, int x2, int y2, bool fullContainsOnly, LeafNodeKind nodeKind, bool containInternalObjects, List<string> internalObjectsFilter)` | `List<Node>` | Get objects in specified screen area with internal objects filter |
| `OnArrowKeyDown(Keys keyCode, bool ctrl, bool shift, bool alt, List<Node> node)` | `void` | Keyboard-based screen axis rotation |
| `SetCustomMouseWheel(int delta, int x, int y)` | `void` | Custom mouse wheel event |
| `SetCustomMouseDown(MouseButtons button, int x, int y)` | `void` | Custom mouse button down event |
| `SetCustomMouseDoubleClick(MouseButtons button, int x, int y)` | `void` | Custom mouse double-click event |
| `SetCustomMouseUp(MouseButtons button, int x, int y)` | `void` | Custom mouse button up event |
| `SetCustomMouseMove(int x, int y)` | `void` | Custom mouse move event |
| `SetPerspectiveCamera(Vertex3D center, float distance, float height, float angle, float rotateModel)` | `void` | Set perspective camera |
| `SelectActiveView(int id)` | `void` | Select view (ID: 0~3) |
| `SetSubVeiw(int count)` | `void` | Create/delete sub-views |
| `GetSubViewCount()` | `int` | Get sub-view count |
| `GetNodeWithPosition(Point point)` | `(Node, Vertex3D)` | Get node and world position at 2D view coordinate |
| `GetSelectSpatialPosition(bool isEdgeEndpointSnapEnabled, bool isEdgeMidpointSnapEnabled, bool isCircleCenterSnapEnabled, bool isPlanePointSnapEnabled)` | `void` | Select 3D position with snap options |
| `GetSelectSpatialSpace()` | `void` | Select 3D space |
| `SetBackgroundOneColor(Color color)` | `void` | Set background to one color |
| `SetBackgroundTwoColor(List<Color> colors, List<float> gradientPosition, bool linear, List<float> vector)` | `void` | Set background to two colors with gradient |
| `SetBackgroundThreeColor(List<Color> colors, List<float> gradientPosition, bool linear, List<float> vector)` | `void` | Set background to three colors with gradient |
