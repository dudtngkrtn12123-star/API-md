## NoteManager (`VIZCore3DX.NET.Manager.NoteManager`)
Base: VIZCoreBase
Note manager. Provides comprehensive note creation, editing, styling, and management for 2D, 3D, and surface notes including multi-color text support.

### Properties

| Property | Type | Description |
|---|---|---|
| `Notes` | `List<NoteItem>` | Note item list |
| `Visible` | `bool` | Show/hide all notes |
| `EnableFontTextureCache` | `bool` | Enable/disable font texture cache. Default: false |
| `SurfaceNoteDefaultValue` | `SurfaceNoteDefaultData` | Surface note dialog default value |

### Events

| Event | Description |
|---|---|
| `OnNoteCreated` | Note creation event |
| `OnNoteDeleted` | Note delete event |
| `OnNoteVisibilityChanged` | Show/hide note event |
| `OnNoteSelectionChanged` | Note selection state change event |
| `OnNoteMoved` | Note move event |

### Methods

#### AddNote2D -- String Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNote2D(string text)` | `void` | Add a 2D note with text |
| `AddNote2D(string text, float x, float y)` | `int` | Add a 2D note at position (x, y). Returns note ID |
| `AddNote2D(string text, float x, float y, NoteStyle style)` | `int` | Add a 2D note at position with style |
| `AddNote2D(string text, float x, float y, object tag)` | `int` | Add a 2D note at position with tag data |
| `AddNote2D(string text, float x, float y, NoteStyle style, object tag)` | `int` | Add a 2D note at position with style and tag |
| `AddNote2D(string text, PointF position)` | `int` | Add a 2D note at PointF position |
| `AddNote2D(string text, PointF position, NoteStyle style)` | `int` | Add a 2D note at PointF position with style |
| `AddNote2D(string text, PointF position, object tag)` | `int` | Add a 2D note at PointF position with tag |
| `AddNote2D(string text, PointF position, NoteStyle style, object tag)` | `int` | Add a 2D note at PointF position with style and tag |

#### AddNote2D -- MultiColorText Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNote2D(MultiColorText text, float x, float y)` | `int` | Add a 2D note with multi-color text at position |
| `AddNote2D(MultiColorText text, float x, float y, NoteStyle style)` | `int` | Add a 2D note with multi-color text, position, and style |
| `AddNote2D(MultiColorText text, float x, float y, object tag)` | `int` | Add a 2D note with multi-color text, position, and tag |
| `AddNote2D(MultiColorText text, float x, float y, NoteStyle style, object tag)` | `int` | Add a 2D note with multi-color text, position, style, and tag |
| `AddNote2D(MultiColorText text, PointF position)` | `int` | Add a 2D note with multi-color text at PointF position |
| `AddNote2D(MultiColorText text, PointF position, NoteStyle style)` | `int` | Add a 2D note with multi-color text at PointF position with style |
| `AddNote2D(MultiColorText text, PointF position, object tag)` | `int` | Add a 2D note with multi-color text at PointF position with tag |
| `AddNote2D(MultiColorText text, PointF position, NoteStyle style, object tag)` | `int` | Add a 2D note with multi-color text at PointF position with style and tag |

#### AddNote2D -- Dialog

| Method | Returns | Description |
|---|---|---|
| `AddNote2DDialog()` | `void` | Add a 2D note via dialog |

#### AddNote3D -- String Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNote3D(string text)` | `void` | Add a 3D note (position selected by user) |
| `AddNote3D(string text, float x, float y, float z)` | `int` | Add a 3D note at position (x, y, z) |
| `AddNote3D(string text, float x, float y, float z, NoteStyle style)` | `int` | Add a 3D note at position with style |
| `AddNote3D(string text, float x, float y, float z, object tag)` | `int` | Add a 3D note at position with tag |
| `AddNote3D(string text, float x, float y, float z, NoteStyle style, object tag)` | `int` | Add a 3D note at position with style and tag |
| `AddNote3D(string text, Vector3D position)` | `int` | Add a 3D note at Vector3D position |
| `AddNote3D(string text, Vertex3D position)` | `int` | Add a 3D note at Vertex3D position |
| `AddNote3D(string text, Vertex3D position, NoteStyle style)` | `int` | Add a 3D note at Vertex3D position with style |
| `AddNote3D(string text, Vertex3D position, object tag)` | `int` | Add a 3D note at Vertex3D position with tag |
| `AddNote3D(string text, Vertex3D position, NoteStyle style, object tag)` | `int` | Add a 3D note at Vertex3D position with style and tag |

#### AddNote3D -- MultiColorText Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNote3D(MultiColorText text, float x, float y, float z)` | `int` | Add a 3D note with multi-color text at position |
| `AddNote3D(MultiColorText text, float x, float y, float z, NoteStyle style)` | `int` | Add a 3D note with multi-color text, position, and style |
| `AddNote3D(MultiColorText text, float x, float y, float z, object tag)` | `int` | Add a 3D note with multi-color text, position, and tag |
| `AddNote3D(MultiColorText text, float x, float y, float z, NoteStyle style, object tag)` | `int` | Add a 3D note with multi-color text, position, style, and tag |
| `AddNote3D(MultiColorText text, Vertex3D position)` | `int` | Add a 3D note with multi-color text at Vertex3D position |
| `AddNote3D(MultiColorText text, Vertex3D position, NoteStyle style)` | `int` | Add a 3D note with multi-color text at Vertex3D with style |
| `AddNote3D(MultiColorText text, Vertex3D position, object tag)` | `int` | Add a 3D note with multi-color text at Vertex3D with tag |
| `AddNote3D(MultiColorText text, Vertex3D position, NoteStyle style, object tag)` | `int` | Add a 3D note with multi-color text at Vertex3D with style and tag |

#### AddNote3D -- Dialog

| Method | Returns | Description |
|---|---|---|
| `AddNote3DDialog()` | `void` | Add a 3D note via dialog |

#### AddNoteSurface -- String Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNoteSurface(string text)` | `void` | Add a surface note (position selected by user) |
| `AddNoteSurface(string text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ)` | `int` | Add a surface note at position with surface point |
| `AddNoteSurface(string text, Vertex3D position, Vertex3D surface)` | `int` | Add a surface note at Vertex3D position and surface point |
| `AddNoteSurface(string text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, NoteStyle style)` | `int` | Add a surface note with style |
| `AddNoteSurface(string text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, object tag)` | `int` | Add a surface note with tag |
| `AddNoteSurface(string text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, NoteStyle style, object tag)` | `int` | Add a surface note with style and tag |
| `AddNoteSurface(string text, Vertex3D position, Vertex3D surface, NoteStyle style)` | `int` | Add a surface note at Vertex3D with style |
| `AddNoteSurface(string text, Vertex3D position, Vertex3D surface, object tag)` | `int` | Add a surface note at Vertex3D with tag |
| `AddNoteSurface(string text, Vertex3D position, Vertex3D surface, NoteStyle style, object tag)` | `int` | Add a surface note at Vertex3D with style and tag |
| `AddNoteSurface(string text, float surfaceX, float surfaceY, float surfaceZ)` | `void` | Add a surface note at surface point (text position selected by user) |
| `AddNoteSurface(string text, Vertex3D surface)` | `void` | Add a surface note at Vertex3D surface point (text position selected by user) |
| `AddNoteSurface(string text, bool useSymbol, string symbolText)` | `void` | Add a surface note with optional symbol |
| `AddNoteSurfacePickModel(bool useSymbol, string symbolText, int modelNameLevel)` | `void` | Add a surface note by picking a model, with symbol and model name level |

#### AddNoteSurface -- MultiColorText Overloads

| Method | Returns | Description |
|---|---|---|
| `AddNoteSurface(MultiColorText text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ)` | `int` | Add a surface note with multi-color text |
| `AddNoteSurface(MultiColorText text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, NoteStyle style)` | `int` | Add a surface note with multi-color text and style |
| `AddNoteSurface(MultiColorText text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, object tag)` | `int` | Add a surface note with multi-color text and tag |
| `AddNoteSurface(MultiColorText text, float x, float y, float z, float surfaceX, float surfaceY, float surfaceZ, NoteStyle style, object tag)` | `int` | Add a surface note with multi-color text, style, and tag |
| `AddNoteSurface(MultiColorText text, Vertex3D position, Vertex3D surface)` | `int` | Add a surface note with multi-color text at Vertex3D |
| `AddNoteSurface(MultiColorText text, Vertex3D position, Vertex3D surface, NoteStyle style)` | `int` | Add a surface note with multi-color text at Vertex3D with style |
| `AddNoteSurface(MultiColorText text, Vertex3D position, Vertex3D surface, object tag)` | `int` | Add a surface note with multi-color text at Vertex3D with tag |
| `AddNoteSurface(MultiColorText text, Vertex3D position, Vertex3D surface, NoteStyle style, object tag)` | `int` | Add a surface note with multi-color text at Vertex3D with style and tag |

#### AddNoteSurface -- Dialogs

| Method | Returns | Description |
|---|---|---|
| `AddNoteSurfaceDialog()` | `void` | Add a surface note via dialog |
| `AddNoteSurfaceDialog(SurfaceNoteDefaultData defaultValue)` | `void` | Add a surface note via dialog with default values |

#### Delete

| Method | Returns | Description |
|---|---|---|
| `Clear()` | `void` | Clear all notes |
| `Delete(NoteType type)` | `void` | Delete notes by type |
| `Delete(uint id)` | `void` | Delete a note by ID |
| `Delete(List<uint> ids)` | `void` | Delete notes by ID list |
| `Delete(List<NoteItem> items)` | `void` | Delete notes by item list |
| `Delete()` | `void` | Delete selected notes |
| `DeleteByFlag(int flag)` | `void` | Delete notes matching a custom flag |

#### Select

| Method | Returns | Description |
|---|---|---|
| `Select(uint id, bool selection)` | `void` | Select/deselect a note by ID |
| `Select(uint id, bool selection, bool addSelection)` | `void` | Select/deselect a note with add-selection option (addSelection=true adds to existing selection, false clears others first) |

#### Show/Hide

| Method | Returns | Description |
|---|---|---|
| `Show(List<uint> ids, bool visible)` | `void` | Show/hide notes by ID list |
| `Show(List<NoteItem> items, bool visible)` | `void` | Show/hide notes by item list |
| `Show(uint id, bool visible)` | `void` | Show/hide a note by ID |
| `Show(object tag, bool visible)` | `void` | Show/hide notes by tag |
| `ShowByType(bool surfaceNote, bool threeDNote, bool twoDNote, bool visible)` | `void` | Show/hide notes by type (surface, 3D, 2D) |
| `Show(bool visible)` | `void` | Show/hide all notes |

#### Get/Query

| Method | Returns | Description |
|---|---|---|
| `GetCount()` | `int` | Returns the number of note items |
| `GetSelectedCount()` | `int` | Returns the number of selected note items |
| `GetID()` | `List<uint>` | Returns the note ID list |
| `GetItem(int id)` | `NoteItem` | Returns a note item by ID |
| `GetSelectedItems()` | `List<NoteItem>` | Returns the selected note list |
| `GetVisibleItems()` | `List<NoteItem>` | Returns the visible note list |
| `GetTag(int id)` | `object` | Returns the tag data for a note by ID |
| `GetCustomFlag(uint id)` | `int` | Returns the custom flag for a note |

#### Style

| Method | Returns | Description |
|---|---|---|
| `GetStyle()` | `NoteStyle` | Returns the default note style |
| `GetStyle(uint id)` | `NoteStyle` | Returns the style of a specified note |
| `SetStyle(NoteStyle style)` | `void` | Set the default note style |
| `SetStyle(uint id, NoteStyle style)` | `void` | Set style for a specified note |
| `SetStyle(List<NoteItem> note, NoteCustomStyle style)` | `void` | Set style for specified notes |
| `ShowStyleDialog(List<NoteItem> items)` | `DialogResult` | Show note style settings dialog |

#### Edit

| Method | Returns | Description |
|---|---|---|
| `EditNoteTextDialog(NoteItem item)` | `bool` | Edit note text via dialog |
| `EditNoteText(uint noteId, string text)` | `bool` | Edit note text programmatically |
| `CopySelectedItemTitle()` | `bool` | Copy selected note title to clipboard |

#### Depth Test

| Method | Returns | Description |
|---|---|---|
| `EnableDepthTest(uint id, bool enable)` | `void` | Enable/disable depth buffer for a specific note. Default is false; when true, notes may be occluded by model during rotation |
| `EnableDepthTest(bool enable)` | `void` | Enable/disable depth buffer for all notes |

#### Custom Flag

| Method | Returns | Description |
|---|---|---|
| `SetCustomFlag(uint id, int flag)` | `void` | Set custom flag for a note. User-added notes default to 0, API-added notes default to 1 |
| `GetCustomFlag(uint id)` | `int` | Get custom flag for a note |

#### Overlapping Items

| Method | Returns | Description |
|---|---|---|
| `FindOverlappingItems(bool updateData)` | `bool` | Find overlapping notes. updateData: refresh visibility info. Returns true if overlapping items found |
| `FindOverlappingItems(bool updateData, List<uint> includedNote, List<uint> excludedNote)` | `bool` | Find overlapping notes with inclusion/exclusion filters. Pass null for includedNote to include all; pass null for excludedNote to exclude none |

#### Export/Import

| Method | Returns | Description |
|---|---|---|
| `ExportJson(string path)` | `bool` | Export notes to JSON format |
| `ImportJson(string path)` | `bool` | Import notes from JSON format |

#### Display

| Method | Returns | Description |
|---|---|---|
| `UpdateScreenDisplaySize()` | `void` | Refresh display size for all notes on screen |
