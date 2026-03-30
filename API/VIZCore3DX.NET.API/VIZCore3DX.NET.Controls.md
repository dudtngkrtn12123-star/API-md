# Controls Namespace (`VIZCore3DX.NET.Controls`)

UI controls for the 3D viewer.

---

## ViewControl

_(No public constructors, properties, or methods exposed)_

---

## ModelTreeControl

### Constructor
- `ModelTreeControl(VIZCore3DXControl ctrl)`

### Properties
- `IntPtr CompartmentHandle { get/set }`
- `ModelTreeManager ModelTree { get/set }`
- `IntPtr PropertyHandle { get/set }`

### Methods
- `Void HideModelTreeContextMenu()`

---

## CoreControl

### Properties
- `FrameManager Frame { get/set }`
- `LicenseManager License { get/set }`
- `ModelManager Model { get/set }`
- `Object3DManager Object3D { get/set }`
- `ReviewManager Review { get/set }`
- `SectionManager Section { get/set }`
- `SelectionBoxManager SelectionBox { get/set }`
- `SettingManager Setting { get/set }`
- `ViewManager View { get/set }`

---

## NoteControl

### Constructor
- `NoteControl(VIZCore3DXControl mainCtrl)`

---

## MeasureControl

### Constructor
- `MeasureControl(VIZCore3DXControl mainCtrl)`

---

## SectionControl

### Constructors
- `SectionControl()`
- `SectionControl(VIZCore3DXControl mainCtrl)`

---

## SnapshotControl

### Constructor
- `SnapshotControl(VIZCore3DXControl mainCtrl)`

---

## MiniViewControl

### Constructor
- `MiniViewControl(VIZCore3DXControl ctrl)`

---

## UDAControl

### Constructor
- `UDAControl(VIZCore3DXControl mainCtrl)`

### Methods
- `Void Initialize()`

---

## StructureBrowserControl

### Constructor
- `StructureBrowserControl()`

### Properties
- `String SelectedFilePath { get/set }`
- `String SelectedNodePath { get }`

---

## UserViewControl

### Constructor
- `UserViewControl()`

---

## GeometryPropertyControl

### Constructor
- `GeometryPropertyControl()`

### Methods
- `Void CopyToClipboard()`
