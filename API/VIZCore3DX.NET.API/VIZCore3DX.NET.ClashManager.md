## ClashManager (`VIZCore3DX.NET.Manager.ClashManager`)
Base: VIZCoreBase
Clash (interference) test manager. Provides functionality to configure, execute, and retrieve results of clash/interference checks between 3D model groups.

### Nested Types

#### Enum: PerformanceKind
Clash test execution method.

| Value | Description |
|---|---|
| `SingleItem` | Check specified item |
| `AllItems` | Check all items |
| `SelectedItems` | Check selected items |

#### Enum: ResultGroupingOptions
Clash test result grouping options.

| Value | Description |
|---|---|
| `PART` | Group by Part unit |
| `ASSEMBLY` | Group by parent node (Leaf Assembly) unit |

### Properties

| Property | Type | Description |
|---|---|---|
| `ClashTests` | | Clash test items |
| `DicClashID` | | Clash test items (dictionary) |
| `Items` | | Returns the clash test list |
| `ClashTestCount` | | Number of clash tests |
| `IsBusy` | `bool` | Returns whether an asynchronous clash test operation is in progress |
| `IsAssembly` | `bool` | Clash test result type setting |
| `_PerformanceKind` | `PerformanceKind` | Clash test execution type |

### Events

| Event | Description |
|---|---|
| `OnClashTestFinishedEvent` | Clash test completed event |
| `OnClashProgressEvent` | Clash test progress event |

### Methods

| Method | Returns | Description |
|---|---|---|
| `GetItem(int id)` | `ClashTest` | Returns a clash test item by ID |
| `Add(ClashTest item)` | `bool` | Add a clash test |
| `Update(ClashTest item)` | `bool` | Update clash test conditions |
| `Delete(int id)` | `bool` | Delete a clash test by ID |
| `Delete(ClashTest item)` | `void` | Delete a clash test item |
| `DeleteResultItem(ClashTest item)` | `void` | Delete clash test results |
| `Clear()` | `void` | Delete all clash test items |
| `PerformInterferenceCheck(int id)` | `bool` | Execute clash test by ID. Returns true if test started successfully, false if failed |
| `PerformInterferenceCheck(int id, bool progressForm)` | `bool` | Execute clash test by ID with option to show/hide progress form |
| `PerformInterferenceCheck()` | `bool` | (Re-)execute all clash tests |
| `PerformInterferenceCheck(List<int> items)` | `bool` | (Re-)execute clash tests for specified item IDs |
| `PerformInterferenceCheck(List<ClashTest> items)` | `bool` | (Re-)execute clash tests for specified items |
| `GetClashTest(int id)` | `ClashTest` | Returns a clash test item by ID |
| `GetClashTest()` | `List<ClashTest>` | Returns the clash test list |
| `GetProgressItemFromCore(ClashTest item)` | `void` | Returns results during clash test execution |
| `GetResultItemFromCore(ClashTest item)` | `void` | Returns results after clash test completion |
| `GetProgressResultItem(ClashTest item, ResultGroupingOptions option)` | `List<ClashTestResultItem>` | Returns results during clash test with grouping option |
| `GetResultItem(ClashTest clashTest, ResultGroupingOptions option)` | `List<ClashTestResultItem>` | Returns clash test result list |
| `GetResultItem(ClashTest clashTest, int subId, ResultGroupingOptions option)` | `List<ClashTestResultItem>` | Returns moving clash test result list by sub-ID |
| `GetResultAllSubItem(ClashTest clashTest, ResultGroupingOptions option)` | `List<ClashTestResultItem>` | Returns all moving clash test results |
| `ClearResultSymbol()` | `void` | Clear clash test result symbol display |
| `ShowResultSymbol(int id, bool shouldDrawSymbol, bool shouldDrawInfo)` | `void` | Show clash test result symbols |
| `ShowResultSymbol(int id, Color node1Color, Color node2Color, bool shouldChangeColor, bool shouldDrawSymbol, bool shouldDrawInfo)` | `void` | Show clash test result symbols with custom colors |
| `ShowResultSymbol(int id, int subId, List<int> result, float radius, bool fixedSize, Color? symbolColor, bool visibleNumber)` | `void` | Show clash test result symbols with detailed options (radius, fixed size, symbol color, number visibility) |
| `ShowResultSymbol(List<Vertex3D> v, List<ClashResultSymbols> symbol, float radius, bool fixedSize, Color? symbolColor, bool visibleNumber)` | `void` | Show clash test result symbols at specified hot points with custom symbol types |
