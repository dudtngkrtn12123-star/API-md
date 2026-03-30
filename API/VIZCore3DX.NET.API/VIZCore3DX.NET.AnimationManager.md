## AnimationManager (`VIZCore3DX.NET.Manager.AnimationManager`)
Base: VIZCoreBase
Animation manager. Controls animation creation, playback, key management, and export/import of animation data.

### Nested Types

#### Enum: AnimationKeyType
Animation key type.

| Value | Description |
|---|---|
| `MODEL` | Model Key |
| `CAMERA` | Camera Key |
| `MARKER` | Marker Key |

### Properties

| Property | Type | Description |
|---|---|---|
| `Current` | `Animation` | Returns the currently selected Animation |
| `UseEffect` | `bool` | Whether to use (apply) default effects |
| `CurrentPlayingTime` | `float` | Animation playback time (current position) |
| `PlayingTime` | `float` | Total playback time |
| `KeyItems` | `List<AnimationKey>` | Animation key list |

### Events

| Event | Description |
|---|---|
| `OnAnimationPlaybackPositionChangedEvent` | Animation playback position changed event |
| `OnAnimationPlaybackFinishedEvent` | Animation playback finished event |

### Methods

| Method | Returns | Description |
|---|---|---|
| `FromID(int id)` | `Animation` | Get animation by ID |
| `Add(string title)` | `Animation` | Add an animation with the given title |
| `Delete(int id)` | `void` | Delete an animation by ID |
| `Clear()` | `void` | Delete all animations |
| `Select(int id)` | `void` | Select an animation by ID |
| `Start(bool currentPosition, float time)` | `void` | Play animation (from stopped position if currentPosition is true) |
| `Play(bool currentPosition, float time)` | `void` | Play animation (from stopped position if currentPosition is true) |
| `Pause()` | `float` | Pause animation. Returns the paused time |
| `SetAniKeyAnimationUseCameraKeyMode(bool bUseCameraKey)` | `void` | Set whether to use camera key mode (true: enable, false: disable) |
| `SetAniKeyAnimationRepeatMode(bool nRepeat)` | `void` | Set animation repeat mode (true: enable, false: disable) |
| `SetShowAnimationMoveLine(bool bShow)` | `void` | Set whether to show animation movement path |
| `SetCurrentAniKeyAnimation(float fTime)` | `void` | Set current animation cursor position |
| `KeyItem(int keyID)` | `AnimationKey` | Get AnimationKey by key ID |
| `GetKeyItem(int keyID)` | `AnimationKey` | Get Animation Key by key ID |
| `AddKey(float time, AnimationKeyType type, object tag)` | `AnimationKey` | Add an animation key with tag |
| `AddKey(float time, AnimationKeyType type)` | `AnimationKey` | Add an animation key |
| `CreateMakerAniKey(float fTime, string strTitle)` | `int` | Add a marker. Returns marker ID |
| `SetAniKeyTitle(int nID, string strTitle)` | `void` | Edit animation marker title |
| `CopyKey(float time, AnimationKey key)` | `AnimationKey` | Copy an animation key to a new time |
| `MoveKey(AnimationKey key, float time)` | `AnimationKey` | Move an animation key to a new time |
| `MoveKey(int id, float time)` | `void` | Move an animation key by ID to a new time |
| `DeleteKey(int keyID)` | `void` | Delete an animation key by key ID |
| `ScreenToFile(float time, string tempPath)` | `string` | Returns animation scene at a specific time as a file path |
| `ExportAVI(string strFilePath)` | `void` | Save animation to AVI file |
| `ImportAVI(string strFilePath)` | `void` | Open/import animation from AVI file |
| `SetAniKeyAnimationShowEffectMoveAxis(int nAxis)` | `void` | Set animation show-effect axis (0=X, 1=Y, 2=Z) |
| `GetAniKeyAnimationShowEffectMoveAxis()` | `int` | Get animation show-effect axis (0=X, 1=Y, 2=Z) |
| `SetAniKeyAnimationShowEffectTimeLength(float fSecondLength)` | `void` | Set animation show-effect time duration |
| `GetAniKeyAnimationShowEffectTimeLength()` | `float` | Get animation show-effect time duration |
| `SetAniKeyAnimationShowEffectMoveLength(float fMoveLength)` | `void` | Set animation show-effect move distance |
| `GetAniKeyAnimationShowEffectMoveLength()` | `float` | Get animation show-effect move distance |
| `GetAniKeyAnimationNumber()` | `int` | Get number of animations |
| `GetAniKeyAnimationID(int index)` | `int` | Get animation ID by index |
