# VIZCore3DX.NET API Reference - Index

DLL: `VIZCore3DX.NET.dll`
641 public types, 6 namespaces

Source: `VIZCore3DX.NET.xml` (60,570 lines)

---

## Entry Point

| File | Description |
|---|---|
| [VIZCore3DXControl](VIZCore3DX.NET.VIZCore3DXControl.md) | Main UserControl (WinForms). 30+ manager properties, UI, events, progress/wait forms |

---

## Controls Namespace

| File | Description |
|---|---|
| [Controls](VIZCore3DX.NET.Controls.md) | ViewControl, ModelTreeControl, CoreControl, NoteControl, MeasureControl, SectionControl, SnapshotControl, MiniViewControl, UDAControl, StructureBrowserControl, UserViewControl, GeometryPropertyControl |

---

## Manager Namespace

### Core Managers

| File | Description |
|---|---|
| [ViewManager](VIZCore3DX.NET.ViewManager.md) | Camera, rendering, selection, capture, coordinate conversion, background, lighting |
| [ModelManager](VIZCore3DX.NET.ModelManager.md) | Model I/O (Open/Save/Add/Append/Export), format conversion, stream loading, simplified export, markup JSON |
| [Object3DManager](VIZCore3DX.NET.Object3DManager.md) | Show/hide, select, query, delete, rename, copy 3D objects. Sub-managers: Color, Transform, Find, UDA, LockedSelect |

### Annotation & Measurement

| File | Description |
|---|---|
| [MeasureManager](VIZCore3DX.NET.MeasureManager.md) | Position, distance, angle, area, intersection, bounding box, projected area, custom measurements, style, export/import |
| [NoteManager](VIZCore3DX.NET.NoteManager.md) | 2D/3D/Surface notes, MultiColorText, NoteStyle, depth test, custom flags, overlapping detection, export/import |
| [ReviewManager](VIZCore3DX.NET.ReviewManager.md) | Review items management (Measure + Note + UserView combined) |
| [UserViewManager](VIZCore3DX.NET.UserViewManager.md) | User view (snapshot) management |

### Section & Clipping

| File | Description |
|---|---|
| [SectionManager](VIZCore3DX.NET.SectionManager.md) | Section planes, section boxes, clipping, alignment, geometry properties, comments, VIZX export, styling |

### Selection & Grouping

| File | Description |
|---|---|
| [SelectionBoxManager](VIZCore3DX.NET.SelectionBoxManager.md) | Selection boxes, grouping, dividing, merging, labels, VIZ export |

### Search

| File | Description |
|---|---|
| [FindManager](VIZCore3DX.NET.FindManager.md) | QuickSearch, bounding box search, outside parts, function groups |

### Transform

| File | Description |
|---|---|
| [TransformManager](VIZCore3DX.NET.TransformManager.md) | Move, rotate, scale, matrix transform, handle control |

### Color & Appearance

| File | Description |
|---|---|
| [ColorManager](VIZCore3DX.NET.ColorManager.md) | Color, alpha, transparency management |
| [XRayManager](VIZCore3DX.NET.XRayManager.md) | X-Ray mode |
| [PlasticManager](VIZCore3DX.NET.PlasticManager.md) | Plastic mode |

### Model Tree & Structure

| File | Description |
|---|---|
| [ModelTreeManager](VIZCore3DX.NET.ModelTreeManager.md) | Model tree UI, expand/collapse, lock/unlock, context menu |
| [StructureManager](VIZCore3DX.NET.StructureManager.md) | Create/move/copy/rename/link nodes and bodies |

### Frame & Grid

| File | Description |
|---|---|
| [FrameManager](VIZCore3DX.NET.FrameManager.md) | Coordinate frame (ship grid) display and operations |

### UDA (User Defined Attributes)

| File | Description |
|---|---|
| [UDAManager](VIZCore3DX.NET.UDAManager.md) | UDA property CRUD, category/name/value queries |

### Animation

| File | Description |
|---|---|
| [AnimationManager](VIZCore3DX.NET.AnimationManager.md) | Animation creation, playback, key management, AVI export/import |

### Clash Detection

| File | Description |
|---|---|
| [ClashManager](VIZCore3DX.NET.ClashManager.md) | Clash/interference test configuration, execution, result grouping, symbol display |

### Snapshot

| File | Description |
|---|---|
| [SnapshotManager](VIZCore3DX.NET.SnapshotManager.md) | Snapshot creation, restore, clone, JSON export/import |

### Mouse & Input

| File | Description |
|---|---|
| [MouseBasedObjectMoveManager](VIZCore3DX.NET.MouseBasedObjectMoveManager.md) | Mouse-based object move/rotate, custom plane, moving range |
| [LockedSelectManager](VIZCore3DX.NET.LockedSelectManager.md) | Locked object selection |

### System

| File | Description |
|---|---|
| [LicenseManager](VIZCore3DX.NET.LicenseManager.md) | License authentication (file/server), reconnect |
| [SettingManager](VIZCore3DX.NET.SettingManager.md) | Settings load/export |

---

## Data Types

| File | Description |
|---|---|
| [DataTypes](VIZCore3DX.NET.DataTypes.md) | Node, Vertex3D, Vector3D, Matrix3D, BoundBox3D, CameraData, SelectionBox, Section, SectionPlane, NoteItem, MeasureItem, ReviewItem, SnapshotItem, ClashTest, ClashTestResultItem, Object3DProperty, Objects3DProperty, SettingItems, FrameItem, ModelInformation, SelectionBoxController, MeasureCustomStyle, MeasureStyle, NoteStyle, NoteCustomStyle, Animation, AnimationKey |

---

## Enums

| File | Description |
|---|---|
| [Enums](VIZCore3DX.NET.Enums.md) | NodeKind, Object3DKind, Object3dFilter, Axis, RenderModes, Projections, CameraDirection, NavigationModes, NoteKind, NoteType, MeasureKind, AngleFormat, Products, LicenseResults, MouseControls, LanguageKind, etc. |

---

## Event & Interop

| File | Description |
|---|---|
| [EventInterop](VIZCore3DX.NET.EventInterop.md) | EventManager, VIZCoreBase |
