# VIZCore3DX.Core — 검색, 선택, X-Ray 하이라이트, 초기화 안내서

> 대상: **VIZCore3DX.Core.dll** (Low-level 3D 엔진)
> VIZCore3DX.NET.dll / VIZCore3D.NET.dll 과는 다른 API 체계입니다.
> 참조: `D:\API\VIZCore3DX.Core-API.md`, `D:\API\VIZCore3DX.Core-WebDocs.md`

---

## 목차

1. [개요 — X-Ray 하이라이트 원리](#1-개요--x-ray-하이라이트-원리)
2. [전제 조건 — Core 초기화 및 모델 로딩](#2-전제-조건--core-초기화-및-모델-로딩)
3. [Step 1: 검색 (Query)](#3-step-1-검색-query)
4. [Step 2: 선택 (Selection)](#4-step-2-선택-selection)
5. [Step 3: X-Ray 하이라이트](#5-step-3-x-ray-하이라이트)
6. [Step 4: 화면 초기화 (Reset)](#6-step-4-화면-초기화-reset)
7. [통합 예제 — 전체 워크플로우](#7-통합-예제--전체-워크플로우)
8. [통합 예제 — 유틸리티 클래스](#8-통합-예제--유틸리티-클래스)
9. [API 레퍼런스 요약](#9-api-레퍼런스-요약)

---

## 1. 개요 — X-Ray 하이라이트 원리

VIZCore3DX.Core.dll에는 `XRayManager`가 **없습니다** (VIZCore3DX.NET.dll 전용 기능).
대신 아래 두 가지 속성을 조합하여 동일한 X-Ray 효과를 구현합니다:

```
┌─────────────────────────────────────────────────────────┐
│  View.OverrideColorAlpha = 반투명 회색                    │
│  → 모든 객체가 반투명하게 변함 (유령처럼)                    │
│                                                         │
│  대상 노드.IsOverrideColorIgnored = true                  │
│  → 해당 노드만 Override 무시 → 원래 색상으로 선명하게 표시     │
│                                                         │
│  결과: 대상만 강조되고 나머지는 반투명 = X-Ray 효과           │
└─────────────────────────────────────────────────────────┘
```

### 전체 워크플로우

```
검색 (Query) → 선택 (Selection) → X-Ray 하이라이트 → 카메라 맞춤 → ... → 초기화 (Reset)
```

---

## 2. 전제 조건 — Core 초기화 및 모델 로딩

```csharp
// Core 생성 및 초기화 (이미 완료된 상태를 전제)
VIZCore3DX.Core core = new VIZCore3DX.Core();
core.SettingsManager.Load();
core.ViewManager.View.Initialize(panel3D.Handle);

// 모델 열기
List<VIZCore3DX.Entity> entities = core.OpenFile(@"C:\Models\sample.vizx");

// View 참조 (이후 코드에서 반복 사용)
VIZCore3DX.View view = core.ViewManager.View;
```

---

## 3. Step 1: 검색 (Query)

`QueryCondition`과 `Scene.Query()`를 사용하여 다양한 조건으로 노드를 검색합니다.

### 3-1. 노드 이름으로 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = "Pipe";  // "Pipe"가 포함된 모든 노드

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
// result.NodeCount → 검색된 노드 수
// result.IsEmpty   → 결과 없음 여부
```

### 3-2. 노드 이름 — 대소문자 구분

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = "PIPE";
condition.IsNodeNameCaseSensitive = true;  // 대소문자 정확히 일치

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-3. 노드 이름 — 정규식 패턴

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = @"^Pipe-\d{3}$";  // "Pipe-001", "Pipe-123" 등
condition.IsNodeNameRegex = true;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-4. 노드 타입으로 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();
// 플래그 조합 가능: Assembly(1), Part(2), Body(4), BodySet(8), Face(16)
condition.NodeType = VIZCore3DX.QueryNodeType.Part;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

```csharp
// 복수 타입 조합
var condition = new VIZCore3DX.QueryCondition();
condition.NodeType = VIZCore3DX.QueryNodeType.Part | VIZCore3DX.QueryNodeType.Body;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-5. 가시성 조건으로 검색

```csharp
// 보이는 노드만 검색
var condition = new VIZCore3DX.QueryCondition();
condition.IsVisible = true;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-6. 단말 노드(Leaf)만 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.IsLeaf = true;  // 자식이 없는 최하위 노드만

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-7. 노드 레벨로 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.NodeLevel = 2;  // 트리에서 2단계 레벨 노드만

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-8. 바운딩 박스(영역)로 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.BoundingBox = new VIZCore3DX.BoundingBox3(
    new VIZCore3DX.Vector3(0, 0, 0),       // Min
    new VIZCore3DX.Vector3(100, 100, 100)   // Max
);
// 관계 조건: Contain(8) = 영역 안에 완전히 포함된 것만
condition.BoundingBoxRelation = VIZCore3DX.QueryBoundingBoxRelation.Contain;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

```csharp
// 영역과 겹치는 모든 노드 (걸쳐있는 것 포함)
condition.BoundingBoxRelation = VIZCore3DX.QueryBoundingBoxRelation.Overlap
                              | VIZCore3DX.QueryBoundingBoxRelation.Contain
                              | VIZCore3DX.QueryBoundingBoxRelation.Within;
```

### 3-9. 노드 속성(Attribute)으로 검색

```csharp
var condition = new VIZCore3DX.QueryCondition();

// 속성 조건 추가
var attrCondition = new VIZCore3DX.NodeAttributeQueryCondition();
attrCondition.Category = "General";
attrCondition.Name = "Material";
attrCondition.Value = "Steel";
attrCondition.Operator = VIZCore3DX.NodeAttributeQueryConditionOperator.Match;

condition.NodeAttributeQueryConditions.Add(attrCondition);

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

```csharp
// 복수 속성 조건 (AND/OR)
var attr1 = new VIZCore3DX.NodeAttributeQueryCondition();
attr1.Category = "General";
attr1.Name = "Material";
attr1.Value = "Steel";
attr1.Operator = VIZCore3DX.NodeAttributeQueryConditionOperator.Match;

var attr2 = new VIZCore3DX.NodeAttributeQueryCondition();
attr2.Category = "General";
attr2.Name = "Size";
attr2.Value = "100";
attr2.Operator = VIZCore3DX.NodeAttributeQueryConditionOperator.GreaterThanOrEqual;

condition.NodeAttributeQueryConditions.Add(attr1);
condition.NodeAttributeQueryConditions.Add(attr2);

// AND(0): 모든 조건 충족 | OR(1): 하나라도 충족
condition.NodeAttributeQueryConditionsLogicalOperator =
    VIZCore3DX.NodeAttributeQueryConditionsLogicalOperator.And;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-10. 조건 복합 — 이름 + 타입 + 가시성

```csharp
var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = "Valve";
condition.NodeType = VIZCore3DX.QueryNodeType.Part;
condition.IsVisible = true;

VIZCore3DX.QueryResult result = core.Scene.Query(condition);
```

### 3-11. NodeFilter 기반 검색 (간편 필터)

```csharp
// 현재 선택된 노드만 가져오기
VIZCore3DX.QueryResult selected = core.Scene.Query(VIZCore3DX.NodeFilter.Selected);

// 선택된 것 중 단말 노드만
VIZCore3DX.QueryResult selectedLeaf = core.Scene.Query(VIZCore3DX.NodeFilter.SelectedLeaf);

// 선택 해제된 노드
VIZCore3DX.QueryResult deselected = core.Scene.Query(VIZCore3DX.NodeFilter.Deselected);

// 전체 노드
VIZCore3DX.QueryResult all = core.Scene.Query(VIZCore3DX.NodeFilter.All);

// 루트 노드만
VIZCore3DX.QueryResult root = core.Scene.Query(VIZCore3DX.NodeFilter.Root);
```

### 3-12. 결과 재필터링 (2단계 검색)

```csharp
// 1차: "Pipe" 검색
var condition1 = new VIZCore3DX.QueryCondition();
condition1.NodeName = "Pipe";
VIZCore3DX.QueryResult step1 = core.Scene.Query(condition1);

// 2차: 1차 결과에서 보이는 Part만 추출
var condition2 = new VIZCore3DX.QueryCondition();
condition2.NodeType = VIZCore3DX.QueryNodeType.Part;
condition2.IsVisible = true;
VIZCore3DX.QueryResult step2 = step1.Filter(condition2);
```

### 3-13. 특정 노드 하위에서 검색

```csharp
// 특정 노드의 자식 범위 내에서만 검색
VIZCore3DX.Node parentNode = /* 부모 노드 */;

var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = "Flange";

VIZCore3DX.QueryResult result = parentNode.Query(condition);
```

### 3-14. 비동기 검색 (대용량 모델)

```csharp
// 진행률 이벤트 등록
core.Scene.QueryProgressChanged += (sender, e) =>
{
    // e.Progress → 진행률 (0~100)
};

core.Scene.QueryCompleted += (sender, e) =>
{
    // e.Result → QueryResult
    VIZCore3DX.QueryResult result = e.Result;
};

var condition = new VIZCore3DX.QueryCondition();
condition.NodeName = "Pipe";
core.Scene.QueryAsync(condition);
```

### 3-15. 사용 가능한 속성 카테고리/이름/값 조회

```csharp
// 전체 속성 카테고리 목록
List<string> categories = core.Scene.GetNodeAttributeCategories();

// 특정 카테고리의 속성 이름 목록
List<string> names = core.Scene.GetNodeAttributeNames("General");

// 특정 속성의 값 목록
List<string> values = core.Scene.GetNodeAttributeValues("General", "Material");
```

---

## 4. Step 2: 선택 (Selection)

### 4-1. QueryResult로 일괄 선택

```csharp
// 검색 결과 전체를 선택 상태로 설정
// SelectNodes(isSelected, isExtended)
//   isSelected: true=선택, false=해제
//   isExtended: true=기존 선택 유지 + 추가, false=기존 선택 해제 후 새로 선택
result.SelectNodes(true, false);
```

### 4-2. 개별 노드 선택

```csharp
foreach (var entity in result.Entities)
{
    foreach (var node in entity.Nodes)
    {
        node.IsSelected = true;
    }
}
```

### 4-3. Scene을 통한 노드 목록 선택

```csharp
List<VIZCore3DX.Node> nodes = /* 노드 목록 */;

// 선택 + 확장 모드
core.Scene.SelectNodes(nodes, true, false);
```

### 4-4. 선택 상태 세밀 제어

```csharp
// NodeSelectionState: Deselected(0), DirectSelected(1),
//                     IndirectSelected(2), LockedDeselected(3)

// 개별 노드
node.SelectionState = VIZCore3DX.NodeSelectionState.DirectSelected;

// 일괄 설정
result.SetNodesSelectionState(VIZCore3DX.NodeSelectionState.DirectSelected);

// Scene을 통해
core.Scene.SetNodesSelectionState(nodes, VIZCore3DX.NodeSelectionState.DirectSelected);
```

### 4-5. 전체 선택 / 전체 해제 / 반전

```csharp
// 전체 선택
core.SelectionManager.SelectAllNodes(true);

// 전체 해제
core.SelectionManager.SelectAllNodes(false);

// 선택 반전
core.SelectionManager.InvertSelectionAllNodes();
```

### 4-6. 박스 선택 (대화형)

```csharp
// 박스 선택 모드 활성화
// isExtended: true=기존 선택에 추가, shouldRepeat: true=반복 선택 가능
core.SelectionManager.ActivateBoxSelection(false, false);

// 박스 선택 모드 비활성화
core.SelectionManager.DeactivateBoxSelection();
```

### 4-7. 선택 변경 이벤트 감지

```csharp
core.Scene.SelectionChanged += (sender, e) =>
{
    // 현재 선택된 노드 조회
    VIZCore3DX.QueryResult selected =
        core.Scene.Query(VIZCore3DX.NodeFilter.DirectSelected);

    Console.WriteLine($"선택 노드 수: {selected.NodeCount}");
};
```

---

## 5. Step 3: X-Ray 하이라이트

### 5-1. 기본 X-Ray — OverrideColorAlpha 방식

```csharp
// ── X-Ray 켜기 ──────────────────────────────────────────

// 1) 전체 모델을 반투명 회색으로 덮기
view.OverrideColorAlpha = new VIZCore3DX.Color4(
    200,    // R (회색)
    200,    // G
    200,    // B
    30      // A (투명도: 0=완전투명, 255=불투명) — 낮을수록 투명
);

// 2) 하이라이트 대상 노드만 Override 무시 → 원래 색상으로 선명하게 보임
result.SetNodesOverrideColorIgnored(true);
```

### 5-2. X-Ray + 강조 색상 지정

```csharp
// 1) 전체 모델 반투명
view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);

// 2) 대상 노드 Override 무시
result.SetNodesOverrideColorIgnored(true);

// 3) 대상 노드에 강조 색상 적용 (빨간색 불투명)
result.SetNodesCustomColorAlpha(new VIZCore3DX.Color4(255, 50, 50, 255));
```

### 5-3. X-Ray + 카메라 맞춤 (Fit)

```csharp
// 1) X-Ray 설정
view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);
result.SetNodesOverrideColorIgnored(true);

// 2) 카메라를 검색 결과에 맞춤 (애니메이션 0.5초)
view.Camera.Fit(result, TimeSpan.FromMilliseconds(500));
```

### 5-4. X-Ray — 개별 노드 제어

```csharp
// 전체 반투명
view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);

// 특정 노드만 하이라이트
foreach (var entity in result.Entities)
{
    foreach (var node in entity.Nodes)
    {
        node.IsOverrideColorIgnored = true;   // Override 무시 → 선명하게
        node.CustomColor = new VIZCore3DX.Color4(255, 100, 0, 255);  // 주황색
    }
}
```

### 5-5. 투명도 수준별 X-Ray 효과

```csharp
// 약한 X-Ray (나머지 모델이 약간 보임)
view.OverrideColorAlpha = new VIZCore3DX.Color4(180, 180, 180, 80);

// 중간 X-Ray
view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 40);

// 강한 X-Ray (나머지 모델이 거의 안보임)
view.OverrideColorAlpha = new VIZCore3DX.Color4(220, 220, 220, 10);
```

### 5-6. 선택 외곽선과 함께 사용

```csharp
// 선택 외곽선 + X-Ray 조합으로 더 강한 시각적 강조
view.IsSelectionOutlineEnabled = true;   // 선택 외곽선 활성화
view.IsSelectionColorEnabled = true;     // 선택 색상 활성화

// X-Ray 설정
view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);
result.SetNodesOverrideColorIgnored(true);

// 선택 상태로 설정 → 외곽선 표시
result.SelectNodes(true, false);
```

---

## 6. Step 4: 화면 초기화 (Reset)

### 6-1. X-Ray 해제 (Override 색상 제거)

```csharp
// Override 색상 제거 → 모든 객체가 원래 불투명 상태로
view.OverrideColorAlpha = null;
```

### 6-2. OverrideColorIgnored 플래그 초기화

```csharp
// 전체 노드의 IsOverrideColorIgnored를 false로 초기화
VIZCore3DX.QueryResult allNodes = core.Scene.Query(VIZCore3DX.NodeFilter.All);
allNodes.SetNodesOverrideColorIgnored(false);
```

### 6-3. 커스텀 색상 초기화

```csharp
// 전체 노드의 CustomColor / CustomAlpha 제거 → 원본 색상 복원
VIZCore3DX.QueryResult allNodes = core.Scene.Query(VIZCore3DX.NodeFilter.All);
allNodes.SetNodesCustomColor(null);       // 커스텀 색상 제거
allNodes.SetNodesCustomAlpha(null);       // 커스텀 투명도 제거
allNodes.SetNodesCustomColorAlpha(null);  // 색상+투명도 동시 제거
```

### 6-4. 선택 해제

```csharp
core.SelectionManager.SelectAllNodes(false);
```

### 6-5. 가시성 복원

```csharp
// 전체 노드 표시
VIZCore3DX.QueryResult allNodes = core.Scene.Query(VIZCore3DX.NodeFilter.All);
allNodes.SetNodesVisible(true);
```

### 6-6. 카메라 초기화

```csharp
// 전체 모델이 보이도록 카메라 맞춤
view.Camera.Fit();

// 또는 특정 방향으로 초기화
view.Camera.Initialize();
view.Camera.Initialize(VIZCore3DX.CameraDirection.ISO);
```

### 6-7. 노드 필터 초기화

```csharp
view.ResetNodeFilter();
```

### 6-8. 전체 초기화 (All-in-One)

```csharp
private void ResetAll()
{
    // 1) X-Ray 해제
    view.OverrideColorAlpha = null;

    // 2) 전체 노드 상태 초기화
    VIZCore3DX.QueryResult allNodes = core.Scene.Query(VIZCore3DX.NodeFilter.All);
    allNodes.SetNodesOverrideColorIgnored(false);
    allNodes.SetNodesCustomColorAlpha(null);
    allNodes.SetNodesVisible(true);

    // 3) 선택 해제
    core.SelectionManager.SelectAllNodes(false);

    // 4) 노드 필터 초기화
    view.ResetNodeFilter();

    // 5) 카메라 전체 보기
    view.Camera.Fit();
}
```

---

## 7. 통합 예제 — 전체 워크플로우

### 예제 A: 이름 검색 → X-Ray 하이라이트 → 초기화

```csharp
// ── 검색 + X-Ray ────────────────────────────────────────
private VIZCore3DX.QueryResult lastHighlightResult;

private void HighlightByName(string keyword)
{
    if (core.IsFileOpened == false) return;

    // 이전 하이라이트 초기화
    ResetHighlight();

    // 1) 검색
    var condition = new VIZCore3DX.QueryCondition();
    condition.NodeName = keyword;
    condition.IsVisible = true;

    VIZCore3DX.QueryResult result = core.Scene.Query(condition);

    if (result.IsEmpty)
    {
        System.Windows.Forms.MessageBox.Show(
            "검색 결과가 없습니다.", "검색",
            System.Windows.Forms.MessageBoxButtons.OK,
            System.Windows.Forms.MessageBoxIcon.Information);
        return;
    }

    // 2) 선택
    result.SelectNodes(true, false);

    // 3) X-Ray 하이라이트
    view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);
    result.SetNodesOverrideColorIgnored(true);

    // 4) 카메라 맞춤
    view.Camera.Fit(result, TimeSpan.FromMilliseconds(500));

    // 결과 보관 (초기화 시 사용)
    lastHighlightResult = result;
}

// ── 초기화 ──────────────────────────────────────────────
private void ResetHighlight()
{
    // Override 색상 제거
    view.OverrideColorAlpha = null;

    // 이전 결과의 플래그 초기화
    if (lastHighlightResult != null && !lastHighlightResult.IsEmpty)
    {
        lastHighlightResult.SetNodesOverrideColorIgnored(false);
        lastHighlightResult.SetNodesCustomColorAlpha(null);
        lastHighlightResult = null;
    }

    // 선택 해제
    core.SelectionManager.SelectAllNodes(false);

    // 카메라 전체 보기
    view.Camera.Fit();
}
```

### 예제 B: 속성 검색 → 색상 강조 X-Ray → 초기화

```csharp
private void HighlightByAttribute(string category, string name, string value)
{
    if (core.IsFileOpened == false) return;

    ResetHighlight();

    // 1) 속성 조건 검색
    var condition = new VIZCore3DX.QueryCondition();
    var attrCond = new VIZCore3DX.NodeAttributeQueryCondition();
    attrCond.Category = category;
    attrCond.Name = name;
    attrCond.Value = value;
    attrCond.Operator = VIZCore3DX.NodeAttributeQueryConditionOperator.Match;
    condition.NodeAttributeQueryConditions.Add(attrCond);

    VIZCore3DX.QueryResult result = core.Scene.Query(condition);
    if (result.IsEmpty) return;

    // 2) X-Ray + 강조 색상
    view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);
    result.SetNodesOverrideColorIgnored(true);
    result.SetNodesCustomColorAlpha(new VIZCore3DX.Color4(255, 80, 0, 255));  // 주황색 강조
    result.SelectNodes(true, false);

    // 3) 카메라 맞춤
    view.Camera.Fit(result, TimeSpan.FromMilliseconds(500));

    lastHighlightResult = result;
}
```

### 예제 C: 공간 영역 검색 → X-Ray

```csharp
private void HighlightByBoundingBox(VIZCore3DX.BoundingBox3 bbox)
{
    if (core.IsFileOpened == false) return;

    ResetHighlight();

    // 1) 바운딩 박스 영역 내 노드 검색
    var condition = new VIZCore3DX.QueryCondition();
    condition.BoundingBox = bbox;
    condition.BoundingBoxRelation = VIZCore3DX.QueryBoundingBoxRelation.Contain;
    condition.IsVisible = true;

    VIZCore3DX.QueryResult result = core.Scene.Query(condition);
    if (result.IsEmpty) return;

    // 2) X-Ray 하이라이트
    view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);
    result.SetNodesOverrideColorIgnored(true);
    result.SelectNodes(true, false);

    view.Camera.Fit(result, TimeSpan.FromMilliseconds(500));

    lastHighlightResult = result;
}
```

### 예제 D: 복합 조건 검색 → 다중 색상 X-Ray

```csharp
private void HighlightMultipleGroups()
{
    if (core.IsFileOpened == false) return;

    ResetHighlight();

    // 전체 모델 반투명
    view.OverrideColorAlpha = new VIZCore3DX.Color4(200, 200, 200, 30);

    // 그룹 1: "Pipe" → 빨간색
    var cond1 = new VIZCore3DX.QueryCondition();
    cond1.NodeName = "Pipe";
    VIZCore3DX.QueryResult group1 = core.Scene.Query(cond1);
    if (!group1.IsEmpty)
    {
        group1.SetNodesOverrideColorIgnored(true);
        group1.SetNodesCustomColorAlpha(new VIZCore3DX.Color4(255, 50, 50, 255));
    }

    // 그룹 2: "Valve" → 파란색
    var cond2 = new VIZCore3DX.QueryCondition();
    cond2.NodeName = "Valve";
    VIZCore3DX.QueryResult group2 = core.Scene.Query(cond2);
    if (!group2.IsEmpty)
    {
        group2.SetNodesOverrideColorIgnored(true);
        group2.SetNodesCustomColorAlpha(new VIZCore3DX.Color4(50, 100, 255, 255));
    }

    // 그룹 3: "Flange" → 초록색
    var cond3 = new VIZCore3DX.QueryCondition();
    cond3.NodeName = "Flange";
    VIZCore3DX.QueryResult group3 = core.Scene.Query(cond3);
    if (!group3.IsEmpty)
    {
        group3.SetNodesOverrideColorIgnored(true);
        group3.SetNodesCustomColorAlpha(new VIZCore3DX.Color4(50, 200, 50, 255));
    }

    view.Camera.Fit();
}
```

---

## 8. 통합 예제 — 유틸리티 클래스

재사용 가능한 유틸리티 클래스로 X-Ray 하이라이트를 캡슐화합니다.

```csharp
using System;
using System.Collections.Generic;

namespace MyApp
{
    /// <summary>
    /// VIZCore3DX.Core 기반 X-Ray 하이라이트 유틸리티
    /// </summary>
    public class XRayHighlighter
    {
        private readonly VIZCore3DX.Core _core;
        private readonly VIZCore3DX.View _view;
        private readonly List<VIZCore3DX.QueryResult> _highlightedResults = new List<VIZCore3DX.QueryResult>();

        // 기본 X-Ray 색상 (반투명 회색)
        private VIZCore3DX.Color4 _xrayColor = new VIZCore3DX.Color4(200, 200, 200, 30);

        public XRayHighlighter(VIZCore3DX.Core core)
        {
            _core = core;
            _view = core.ViewManager.View;
        }

        /// <summary>X-Ray 배경 투명도 설정 (0=완전투명, 255=불투명)</summary>
        public byte XRayAlpha
        {
            get => _xrayColor.A;
            set => _xrayColor = new VIZCore3DX.Color4(_xrayColor.R, _xrayColor.G, _xrayColor.B, value);
        }

        /// <summary>이름으로 검색 후 X-Ray 하이라이트</summary>
        public VIZCore3DX.QueryResult HighlightByName(string keyword, VIZCore3DX.Color4? highlightColor = null)
        {
            var condition = new VIZCore3DX.QueryCondition();
            condition.NodeName = keyword;
            return Highlight(condition, highlightColor);
        }

        /// <summary>QueryCondition으로 검색 후 X-Ray 하이라이트</summary>
        public VIZCore3DX.QueryResult Highlight(VIZCore3DX.QueryCondition condition, VIZCore3DX.Color4? highlightColor = null)
        {
            VIZCore3DX.QueryResult result = _core.Scene.Query(condition);
            if (result.IsEmpty) return result;

            // 첫 번째 하이라이트 시 X-Ray 모드 활성화
            if (_highlightedResults.Count == 0)
                _view.OverrideColorAlpha = _xrayColor;

            // Override 무시 + 선택
            result.SetNodesOverrideColorIgnored(true);
            result.SelectNodes(true, true);

            // 강조 색상 (선택적)
            if (highlightColor.HasValue)
                result.SetNodesCustomColorAlpha(highlightColor.Value);

            _highlightedResults.Add(result);
            return result;
        }

        /// <summary>카메라를 마지막 하이라이트 결과에 맞춤</summary>
        public void FitToLastResult(TimeSpan? duration = null)
        {
            if (_highlightedResults.Count == 0) return;
            var lastResult = _highlightedResults[_highlightedResults.Count - 1];
            _view.Camera.Fit(lastResult, duration ?? TimeSpan.FromMilliseconds(500));
        }

        /// <summary>모든 하이라이트 해제 및 화면 초기화</summary>
        public void Reset()
        {
            // 1) Override 색상 제거
            _view.OverrideColorAlpha = null;

            // 2) 하이라이트 결과들 초기화
            foreach (var result in _highlightedResults)
            {
                if (!result.IsEmpty)
                {
                    result.SetNodesOverrideColorIgnored(false);
                    result.SetNodesCustomColorAlpha(null);
                }
            }
            _highlightedResults.Clear();

            // 3) 선택 해제
            _core.SelectionManager.SelectAllNodes(false);

            // 4) 카메라 전체 보기
            _view.Camera.Fit();
        }

        /// <summary>X-Ray 활성 여부</summary>
        public bool IsActive => _highlightedResults.Count > 0;
    }
}
```

### 유틸리티 클래스 사용 예시

```csharp
// 초기화
var xray = new XRayHighlighter(core);

// 이름 검색 → X-Ray (원래 색상)
xray.HighlightByName("Pipe");
xray.FitToLastResult();

// 추가 검색 → X-Ray (커스텀 색상)
xray.HighlightByName("Valve", new VIZCore3DX.Color4(255, 80, 0, 255));

// 조건 검색 → X-Ray
var cond = new VIZCore3DX.QueryCondition();
cond.NodeType = VIZCore3DX.QueryNodeType.Part;
cond.IsLeaf = true;
xray.Highlight(cond, new VIZCore3DX.Color4(0, 150, 255, 255));

// 전체 초기화
xray.Reset();
```

---

## 9. API 레퍼런스 요약

### 검색 관련

| 클래스 | 메서드/속성 | 설명 |
|--------|------------|------|
| `Scene` | `Query(QueryCondition)` | 조건 기반 검색 |
| `Scene` | `Query(NodeFilter)` | 간편 필터 검색 |
| `Scene` | `QueryAsync(QueryCondition)` | 비동기 검색 |
| `Node` | `Query(QueryCondition)` | 하위 노드 범위 검색 |
| `Node` | `Match(QueryCondition)` | 조건 충족 여부 |
| `QueryResult` | `Filter(QueryCondition)` | 결과 재필터링 |

### QueryCondition 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `NodeName` | `string` | 이름 패턴 (부분 일치) |
| `IsNodeNameRegex` | `bool` | 정규식 사용 여부 |
| `IsNodeNameCaseSensitive` | `bool` | 대소문자 구분 |
| `NodeType` | `QueryNodeType` | 노드 타입 플래그 |
| `NodeLevel` | `uint?` | 트리 레벨 |
| `IsVisible` | `bool?` | 가시성 조건 |
| `IsLeaf` | `bool?` | 단말 노드 조건 |
| `SelectionState` | `NodeSelectionState?` | 선택 상태 조건 |
| `BoundingBox` | `BoundingBox3?` | 영역 범위 |
| `BoundingBoxRelation` | `QueryBoundingBoxRelation` | 영역 관계 (플래그) |
| `NodeAttributeQueryConditions` | `List<...>` | 속성 조건 목록 |
| `NodeAttributeQueryConditionsLogicalOperator` | And/Or | 속성 조건 논리 연산 |

### 선택 관련

| 클래스 | 메서드/속성 | 설명 |
|--------|------------|------|
| `Node` | `IsSelected` | 선택 여부 (get/set) |
| `Node` | `SelectionState` | 선택 상태 (get/set) |
| `QueryResult` | `SelectNodes(bool, bool)` | 일괄 선택/해제 |
| `QueryResult` | `SetNodesSelectionState(...)` | 일괄 선택 상태 설정 |
| `Scene` | `SelectNodes(nodes, bool, bool)` | 노드 목록 선택 |
| `SelectionManager` | `SelectAllNodes(bool)` | 전체 선택/해제 |
| `SelectionManager` | `InvertSelectionAllNodes()` | 선택 반전 |
| `SelectionManager` | `ActivateBoxSelection(...)` | 박스 선택 모드 |

### X-Ray 하이라이트 관련

| 클래스 | 메서드/속성 | 설명 |
|--------|------------|------|
| `View` | `OverrideColorAlpha` | 전체 모델 덮어쓰기 색상 (null=해제) |
| `Node` | `IsOverrideColorIgnored` | Override 무시 여부 (set) |
| `Node` | `CustomColor` | 커스텀 색상 (set) |
| `Node` | `CustomAlpha` | 커스텀 투명도 (set) |
| `Node` | `CustomColorAlpha` | 커스텀 색상+투명도 (set) |
| `QueryResult` | `SetNodesOverrideColorIgnored(bool)` | 일괄 Override 무시 |
| `QueryResult` | `SetNodesCustomColor(Color4?)` | 일괄 커스텀 색상 |
| `QueryResult` | `SetNodesCustomAlpha(byte?)` | 일괄 커스텀 투명도 |
| `QueryResult` | `SetNodesCustomColorAlpha(Color4?)` | 일괄 색상+투명도 |

### 초기화 관련

| 클래스 | 메서드/속성 | 설명 |
|--------|------------|------|
| `View` | `OverrideColorAlpha = null` | X-Ray 해제 |
| `View` | `ResetNodeFilter()` | 노드 필터 해제 |
| `Camera` | `Fit()` | 전체 모델 맞춤 |
| `Camera` | `Initialize()` | 카메라 기본 위치 |
| `Camera` | `Initialize(CameraDirection)` | 지정 방향으로 초기화 |
| `QueryResult` | `SetNodesVisible(bool)` | 일괄 가시성 설정 |

### Color4 참고값

| 용도 | R | G | B | A | 설명 |
|------|---|---|---|---|------|
| X-Ray 배경 (기본) | 200 | 200 | 200 | 30 | 반투명 회색 |
| X-Ray 배경 (약한) | 180 | 180 | 180 | 80 | 나머지 모델 약간 보임 |
| X-Ray 배경 (강한) | 220 | 220 | 220 | 10 | 나머지 거의 안보임 |
| 강조 빨간색 | 255 | 50 | 50 | 255 | 불투명 빨강 |
| 강조 주황색 | 255 | 80 | 0 | 255 | 불투명 주황 |
| 강조 파란색 | 50 | 100 | 255 | 255 | 불투명 파랑 |
| 강조 초록색 | 50 | 200 | 50 | 255 | 불투명 초록 |

---

## 참고 문서

| 문서 | 경로 |
|------|------|
| VIZCore3DX.Core API 레퍼런스 | `D:\API\VIZCore3DX.Core-API.md` |
| VIZCore3DX.Core 온라인 문서 | `D:\API\VIZCore3DX.Core-WebDocs.md` |
| 실전 코드 레시피 (COOKBOOK) | `D:\API\COOKBOOK.md` |
| 전체 문서 인덱스 | `D:\API\INDEX.md` |
