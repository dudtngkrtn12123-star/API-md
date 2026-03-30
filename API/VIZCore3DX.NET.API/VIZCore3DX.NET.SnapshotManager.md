## SnapshotManager (`VIZCore3DX.NET.Manager.SnapshotManager`)
Base: VIZCoreBase
Snapshot (UserView) manager. Manages creation, deletion, restoration, and import/export of view snapshots.

### Properties

| Property | Type | Description |
|---|---|---|
| `Snapshots` | `List<SnapshotItem>` | Snapshot item list |

### Events

| Event | Description |
|---|---|
| `OnSnapshotCreated` | Snapshot creation event |
| `OnSnapshotDeleted` | Snapshot delete event |
| `OnSnapshotRestored` | Snapshot restored event |

### Methods

| Method | Returns | Description |
|---|---|---|
| `Add(string text)` | `uint` | Create a snapshot. Returns snapshot ID (1+) |
| `Add(string title, string description)` | `uint` | Create a snapshot with title and description. Returns snapshot ID (1+) |
| `GetItem(uint id)` | `SnapshotItem` | Returns a snapshot by ID |
| `GetActiveSnapshot()` | `SnapshotItem` | Returns the currently active snapshot |
| `SetUserViewImage(uint id, int width, int height, bool initMemoryBuffer, bool closeMemoryBuffer)` | `Image` | Set an image for a snapshot. Returns the generated snapshot image |
| `GetSnapshotImage(uint id)` | `Image` | Returns the snapshot image. Returns NULL if no image exists |
| `Delete(List<SnapshotItem> items)` | `void` | Delete snapshots by item list |
| `Delete(uint id)` | `void` | Delete a snapshot by ID |
| `Clear()` | `void` | Clear all snapshots |
| `Select(uint id)` | `void` | Select a snapshot by ID |
| `GetSnapshotDialogControl()` | `Control` | Get the SnapshotDialog control |
| `EditSnapshotText(uint id, string text)` | `bool` | Edit snapshot text |
| `ShowUserViewDialog()` | `void` | Show the UserView (Viewpoints) dialog |
| `Clone(SnapshotItem snapshotItem, string text)` | `SnapshotItem` | Clone a snapshot with a new name |
| `ExportJson(string path)` | `bool` | Export snapshots to JSON format |
| `ImportJson(string path)` | `bool` | Import snapshots from JSON format |
