## UDAManager (`VIZCore3DX.NET.Manager.UDAManager`)
Base: VIZCoreBase
UDA (User-Defined Attribute/Property) Manager

### Properties
- `Boolean NavigateToParentNode { get/set }` -- Auto-navigate to parent node UDA
- `List<String> Categories { get }` -- List of all UDA categories
- `List<String> Names { get }` -- List of all UDA property names

### Methods
- `List<String> GetNames(String category)` -- Get property names for a specific category
- `UDAItem FromID(InstanceID id, Boolean bottomUp)` -- Get properties of an object by ID. bottomUp: search parent nodes if no properties found
- `UDAItem FromNode(Node node, Boolean bottomUp)` -- Get properties of an object by node. bottomUp: search parent nodes if no properties found
- `Boolean HasKey(InstanceID id, String key)` -- Check if an object contains a specified property key
- `Void Add(InstanceID id, String category, String key, String val)` -- Add a property to an object
- `Void Add(Int32 entityId, Int32 index, String category, String key, String val)` -- Add a property to an object by entity ID and index
- `Void Add(Int32 entityId, Int32 index, String category, Dictionary<String, String> property)` -- Add multiple properties to an object
- `Void Add(List<InstanceID> id, String category, Dictionary<String, String> property)` -- Add properties to multiple objects
- `Void Add(List<InstanceID> id, String category, String key, String val)` -- Add a property to multiple objects
- `Void Add(List<(Int32, Int32)> entrys, String category, Dictionary<String, String> property)` -- Add properties to multiple objects by entry list
- `Void Add(String category, String key, String val)` -- Add a property to selected objects
- `Void UpdateKey(Int32 entityId, Int32 index, String category, String oldKey, String newKey)` -- Update property key of a specified object
- `Void UpdateKey(String category, String oldKey, String newKey)` -- Update property key of selected objects
- `Void Update(Int32 entityId, Int32 index, String category, String key, String val)` -- Update property value of a specified object
- `Void Update(String category, String key, String val)` -- Update property value of selected objects
- `Void Delete(List<Node> nodes)` -- Delete all properties of specified nodes
- `Void Delete(List<InstanceID> instanceIDs, String category, String key)` -- Delete a specific property key from objects
- `Void Delete(Int32 entityId, Int32 index, String category, String key)` -- Delete a specific property of an object
- `Void Delete(String category, String key)` -- Delete a specific property of selected objects
- `Void Clear()` -- Remove all properties
- `List<String> GetValues(String category, String name)` -- Get value list (types) for a property name within a category
- `List<String> GetValues(String key)` -- Get value list (types) for a property key
- `List<Node> GetCategoryNameValueNodes(String category, String name, String val, Boolean valueFullMatch)` -- Get nodes matching category/name/value
- `List<Node> GetCategoryNameValueNodes(String category, String name, String val)` -- Get nodes matching category/name/value
- `List<Node> GetCategoryNameNodes(String category, String name, Boolean fullMatch)` -- Get nodes matching category/name
- `List<Node> GetNodes(String key, String val, List<Node> nodes, Boolean valueFullMatch)` -- Get nodes from a given list that contain/exclude a specific UDA key/value
- `UDAControl GetUDAControl()` -- Get UDA control widget
- `Void ShowUDADialog()` -- Show UDA dialog
- `Void UpdateUDADialogData()` -- Update UDA dialog data
- `Void ShowDataToUDADialog(Int32 nodeIndex)` -- Refresh UDA dialog with data for a specific node
- `UDATreeControl GetUDATreeControl()` -- Get UDA tree control widget
- `Void ShowUDATreeDialog()` -- Show UDA tree dialog
