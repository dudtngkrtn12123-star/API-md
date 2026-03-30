## LockedSelectManager (`VIZCore3DX.NET.Manager.LockedSelectManager`)
Base: VIZCoreBase
Locked Object Selection Manager

### Events
- `Object3DLockedSelectChangedEventHandler OnObject3DLockedSelectChangedEvent` -- Object locked selection state changed event

### Methods
- `Void Add()` -- Add selected objects to locked selection list
- `Void Add(List<(Int32, Int32)> entrys)` -- Add objects to locked selection by entry index list
- `Void Add(List<Node> nodes)` -- Add objects to locked selection by node list
- `Void Delete(List<Node> nodes)` -- Remove objects from locked selection by node list
- `Void Delete(List<(Int32, Int32)> entrys)` -- Remove objects from locked selection by entry index list
- `Void Clear()` -- Remove all locked selections
- `List<Node> List()` -- Get locked selection list
- `Boolean isLockedSelect(Int32 entityID, Int32 index)` -- Check if an object is locked-selected
- `Boolean CanUnlocked(Int32 index)` -- Check if a locked selection can be unlocked
