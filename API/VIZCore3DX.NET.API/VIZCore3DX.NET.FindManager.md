## FindManager (`VIZCore3DX.NET.Manager.FindManager`)
Base: VIZCoreBase
Find Manager

### Methods
- `List<Node> QuickSearch(List<String> keyword, Boolean joinCondition, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)` -- Quick search by keyword list. joinCondition: True=AND, False=OR. assemblyOnly: True=assembly nodes only. visibleOnly: True=visible nodes only. selectedNodeOnly: True=search under selected nodes. fullMatch: True=exact match, False=contains
- `List<Node> QuickSearch(String name, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)` -- Quick search by node name
- `List<Node> QuickSearch(List<Node> resultData, List<String> keyword, Boolean joinCondition, Boolean assemblyOnly, Boolean visibleOnly, Boolean selectedNodeOnly, Boolean fullMatch)` -- Re-search within previous results
- `List<Node> QuickSearch(String name, Boolean fullMatch)` -- Search nodes by name
- `List<Node> QuickSearchFromBoundBox(Node node, Axis axis, Single size, Single startOffset, Single xOffset, Single yOffset, Single zOffset)` -- Search by bounding box relative to a node
- `Void UpperKeywords(List<String> keyword)` -- Convert keyword list to uppercase
- `Void ShowQuickSearchDialog()` -- Show quick search dialog
- `List<Node> GetOutsidePart(Boolean selection)` -- Get exterior parts. selection: whether to select results
- `List<Node> GetOutsideLeafAssembly()` -- Get exterior parts at leaf assembly level
- `Dictionary<String, List<Node>> GetFunctionGroup(String apiKey)` -- Get model grouping data by function type
