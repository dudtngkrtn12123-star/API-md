## ReviewManager (`VIZCore3DX.NET.Manager.ReviewManager`)

Base: `VIZCore3DX.NET.Interop.VIZCoreBase`

### Properties
- `Single ArrowHeadSize { get/set }`
- `Color HighlightedReviewFillColor { get/set }`
- `Color HighlightedReviewStrokeColor { get/set }`
- `List<ReviewItem> Items { get }`
- `MeasureManager Measure { get/set }`
- `NoteManager Note { get/set }`
- `Color SelectedReviewStrokeColor { get/set }`
- `UserViewManager UserView { get/set }`

### Events
- `ReviewChangedEventHandler OnReviewChangedEvent`
- `EventHandler OnReviewDeleteEvent`
- `EventHandler OnReviewHideEvent`
- `ReviewRelatedEventHandler OnReviewRelatedEvent`

### Methods
- `Void Clear()`
- `Void Delete()`
- `Void Delete(Int32 id)`
- `Void Delete(List<Int32> ids)`
- `Int32 GetCount()`
- `Int32 GetID(Int32 index)`
- `ReviewItem GetItem(Int32 id)`
- `Void Select(Int32 id, Boolean selection)`
- `Void Select(Boolean selection)`
- `Void Select(List<Int32> id, Boolean selection)`
- `Void Show(List<Int32> ids, Boolean visible)`
- `Void Show(Boolean visible)`
- `Void Show(Int32 id, Boolean visible)`
- `Void Show(List<ReviewItem> items, Boolean visible)`
- `Boolean UpdateText(Int32 id, String title)`
