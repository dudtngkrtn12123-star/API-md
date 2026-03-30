# VIZZARDX Plugin COOKBOOK — 실전 코드 레시피

> 소스 코드 분석 기반 작성 (2026-02-17)
> 대상: VIZCore3DX.Core + PluginConnector 플러그인 개발

---

## 목차

1. [플러그인 기본 구조](#1-플러그인-기본-구조)
2. [리본 메뉴 생성](#2-리본-메뉴-생성)
3. [DockPanel 생성 및 관리](#3-dockpanel-생성-및-관리)
4. [모델 파일 열기/닫기](#4-모델-파일-열기닫기)
5. [3D 엔진 접근 및 카메라](#5-3d-엔진-접근-및-카메라)
6. [노드 검색 및 선택](#6-노드-검색-및-선택)
7. [객체 색상 변경](#7-객체-색상-변경)
8. [객체 표시/숨김](#8-객체-표시숨김)
9. [선택 이벤트 처리](#9-선택-이벤트-처리)
10. [INI 파일 설정 로드](#10-ini-파일-설정-로드)
11. [Plugin.xml 등록](#11-pluginxml-등록)
12. [전체 스켈레톤: Headless 플러그인](#12-전체-스켈레톤-headless-플러그인)
13. [전체 스켈레톤: UserControl 플러그인](#13-전체-스켈레톤-usercontrol-플러그인)

---

## 1. 플러그인 기본 구조

### 최소 Headless 플러그인

```csharp
using PluginConnector;
using System;
using System.Collections.Generic;

namespace MyPlugin
{
    public class PluginMain : IEntryConnector
    {
        private IPluginService pluginHost;
        private VIZCore3DX.Core vizcore3dx;
        private DevExpress.XtraBars.Ribbon.RibbonControl ribbon;
        private DevExpress.XtraBars.Docking.DockManager dock;

        public PluginMain() { }

        public PluginMain(IPluginService host) : this()
        {
            this.pluginHost = host;

            pluginHost.OnInitializedAppEvent += OnAppInitialized;
            pluginHost.OnModelOpenedEvent += OnModelOpened;
            pluginHost.OnModelClosedEvent += OnModelClosed;
        }

        private void OnAppInitialized(object sender, EventArgs e)
        {
            // 호스트 UI 완전 로드 후 — 리본, 도킹 접근 가능
            ribbon = (DevExpress.XtraBars.Ribbon.RibbonControl)pluginHost.GetRibbonControl();
            dock = (DevExpress.XtraBars.Docking.DockManager)pluginHost.GetDockManager();

            // TODO: 리본 메뉴 생성, DockPanel 생성
        }

        private void OnModelOpened(object sender, EventArgs e)
        {
            // 모델 열기 완료 — 3D 엔진 접근 가능
            vizcore3dx = (VIZCore3DX.Core)pluginHost.GetVIZCore3DX();

            // TODO: 모델 데이터 처리
        }

        private void OnModelClosed(object sender, EventArgs e)
        {
            vizcore3dx = null;
        }
    }
}
```

### 필수 요구사항 체크리스트

- [x] `PluginConnector.dll` 참조 추가
- [x] `VIZCore3DX.Core.dll` 참조 추가 (3D 엔진 사용 시)
- [x] `IEntryConnector` 인터페이스 구현
- [x] 기본 생성자 `public PluginMain() { }` 필수
- [x] `IPluginService` 파라미터 생성자 필수
- [x] Plugin.xml에 등록

---

## 2. 리본 메뉴 생성

### 페이지 + 그룹 + 버튼 추가

```csharp
private void CreateRibbonMenu()
{
    // 1. 리본 페이지 생성
    var page = new DevExpress.XtraBars.Ribbon.RibbonPage();
    page.Text = "My Plugin";
    ribbon.Pages.Insert(0, page);     // 맨 앞에 삽입
    // ribbon.Pages.Add(page);         // 맨 뒤에 추가
    // ribbon.SelectedPage = page;     // 이 페이지를 선택 상태로

    // 2. 그룹 생성
    var group = new DevExpress.XtraBars.Ribbon.RibbonPageGroup();
    group.Text = "Actions";
    group.ShowCaptionButton = false;
    page.Groups.Add(group);

    // 3. 버튼 생성
    var btn = new DevExpress.XtraBars.BarButtonItem();
    btn.Caption = "My Action";
    btn.Name = "btnMyAction";
    btn.Description = "버튼 설명";
    btn.Hint = "마우스 오버 힌트";
    btn.Enabled = true;

    // 아이콘 설정 (리소스 이미지 사용)
    btn.ImageOptions.LargeImage = Properties.Resources.MyIcon_32x32;
    // 또는 파일에서 로드:
    // btn.ImageOptions.LargeImage = System.Drawing.Bitmap.FromFile(@"C:\icons\my.png");

    group.ItemLinks.Add(btn);
    btn.ItemClick += Btn_ItemClick;
}

private void Btn_ItemClick(object sender, DevExpress.XtraBars.ItemClickEventArgs e)
{
    // 버튼 클릭 처리
    System.Windows.Forms.MessageBox.Show("Clicked!");
}
```

### 그룹 구분선 추가

```csharp
var link = group.ItemLinks.Add(btn);
link.BeginGroup = true;   // 이 버튼 앞에 구분선 표시
```

### QuickToolbar에 버튼 추가

```csharp
ribbon.QuickToolbarItemLinks.Add(btn);
```

### 기존 리본 페이지 숨기기

```csharp
var pages = ribbon.TotalPageCategory.GetVisiblePages();
foreach (DevExpress.XtraBars.Ribbon.RibbonPage page in pages)
{
    if (page != myPage)
        page.Visible = false;
}
```

---

## 3. DockPanel 생성 및 관리

### DockPanel 생성

```csharp
private DevExpress.XtraBars.Docking.DockPanel myPanel;
private MyUserControl myContent;

private void CreateDockPanel()
{
    // UserControl 생성
    myContent = new MyUserControl();
    myContent.Dock = System.Windows.Forms.DockStyle.Fill;

    // DockPanel 생성 (Bottom 도킹)
    myPanel = dock.AddPanel(DevExpress.XtraBars.Docking.DockingStyle.Bottom);
    myPanel.SuspendLayout();
    myPanel.Name = "MY_PANEL";
    myPanel.Text = "My Panel Title";
    myPanel.Height = 400;
    myPanel.FloatSize = new System.Drawing.Size(1000, 600);
    myPanel.Options.ShowCloseButton = false;

    // 초기 숨김 상태
    myPanel.Visibility = DevExpress.XtraBars.Docking.DockVisibility.Hidden;

    // UserControl 배치
    myPanel.ControlContainer.Controls.Add(myContent);
    myPanel.ResumeLayout(false);
}
```

### DockPanel 표시/숨김/자동숨김

```csharp
// 표시
myPanel.Visibility = DevExpress.XtraBars.Docking.DockVisibility.Visible;

// 숨김
myPanel.Visibility = DevExpress.XtraBars.Docking.DockVisibility.Hidden;

// 자동 숨김 (슬라이드 아웃)
myPanel.Visibility = DevExpress.XtraBars.Docking.DockVisibility.AutoHide;
```

### DockPanel 중복 생성 방지

```csharp
private DevExpress.XtraBars.Docking.DockPanel FindOrCreatePanel(string name)
{
    foreach (DevExpress.XtraBars.Docking.DockPanel existing in dock.Panels)
    {
        if (existing.Name == name)
            return existing;
    }
    return dock.AddPanel(DevExpress.XtraBars.Docking.DockingStyle.Bottom);
}
```

### DockPanel 정리 (Dispose)

```csharp
public void Dispose()
{
    if (myContent != null)
    {
        myContent.Dispose();
        myContent = null;
    }

    if (myPanel != null && !myPanel.IsDisposed)
    {
        myPanel.Dispose();
        myPanel = null;
    }
}
```

---

## 4. 모델 파일 열기/닫기

### 파일 선택 다이얼로그로 열기

```csharp
private void OpenModel()
{
    var dlg = new System.Windows.Forms.OpenFileDialog();
    dlg.Title = "Open File";
    dlg.Multiselect = true;
    dlg.Filter = "VIZX (*.vizx)|*.vizx|All (*.*)|*.*";

    if (dlg.ShowDialog() != System.Windows.Forms.DialogResult.OK) return;

    var files = new List<string>(dlg.FileNames);
    pluginHost.OpenDocument(files);
}
```

### 코드에서 직접 파일 열기

```csharp
pluginHost.OpenDocument(new List<string> { @"C:\Models\sample.vizx" });
```

### 모델 닫기

```csharp
pluginHost.CloseDocument();
```

---

## 5. 3D 엔진 접근 및 카메라

> `vizcore3dx`는 반드시 `OnModelOpenedEvent` 이후에 사용

### 카메라 초기화 (전체 모델 보기)

```csharp
vizcore3dx.ActiveView.Camera.Initialize();
```

### 카메라 방향 설정

```csharp
// VIZCore3DX.Core API 예시 (정확한 메서드명은 VIZCore3DX.Core-API.md 참조)
vizcore3dx.ActiveView.Camera.SetViewDirection(
    VIZCore3DX.ViewDirection.Front);
```

### 모델 존재 여부 확인

```csharp
private bool HasModel()
{
    return vizcore3dx != null;
}
```

---

## 6. 노드 검색 및 선택

### 이름으로 노드 검색 (VIZCore3DX.Core)

```csharp
// QueryCondition 생성
var query = new VIZCore3DX.QueryCondition();
query.SetNodeName("Pipe*");   // 와일드카드 사용 가능

// 검색 실행
VIZCore3DX.QueryResult result = vizcore3dx.Scene.Query(query);

// 결과 노드 접근
List<VIZCore3DX.Node> nodes = result.Nodes;
foreach (var node in nodes)
{
    // node.Name, node.ID 등 사용
}
```

### 선택 변경 이벤트 (SelectionChanged)

```csharp
// OnModelOpenedEvent에서 등록
vizcore3dx.Scene.SelectionChanged += Scene_SelectionChanged;

private void Scene_SelectionChanged(object sender, VIZCore3DX.NodeEventArgs e)
{
    int selectedCount = e.Nodes.Count;
    foreach (var node in e.Nodes)
    {
        Console.WriteLine($"Selected: {node.Name} (ID: {node.ID})");
    }
}
```

---

## 7. 객체 색상 변경

```csharp
// 노드 목록에 색상 적용 (VIZCore3DX.Core)
var color = System.Drawing.Color.Red;
vizcore3dx.ShapeManager.SetColor(nodes, color);

// 색상 초기화
vizcore3dx.ShapeManager.ResetColor(nodes);
```

---

## 8. 객체 표시/숨김

```csharp
// 숨기기
vizcore3dx.ShapeManager.SetVisible(nodes, false);

// 표시
vizcore3dx.ShapeManager.SetVisible(nodes, true);

// 전체 표시
vizcore3dx.ShapeManager.ShowAll();
```

---

## 9. 선택 이벤트 처리

```csharp
// 이벤트 등록 (OnModelOpenedEvent 안에서)
vizcore3dx.Scene.SelectionChanged += (sender, e) =>
{
    if (e.Nodes.Count == 0) return;

    // 첫 번째 선택 노드의 정보
    var node = e.Nodes[0];
    string name = node.Name;
    int id = node.ID;

    // UI 업데이트 (WinForms thread-safe)
    this.BeginInvoke(new Action(() =>
    {
        labelInfo.Text = $"Selected: {name}";
    }));
};
```

---

## 10. INI 파일 설정 로드

DefaultFilterPlugin에서 사용하는 INI 파일 기반 설정 패턴:

```csharp
private void LoadConfig()
{
    // 플러그인 DLL 위치 기준 INI 파일 경로 계산
    var asm = typeof(PluginMain).Assembly;
    string dir = System.IO.Path.GetDirectoryName(asm.Location);
    string iniFile = System.IO.Path.Combine(dir, "MyPlugin.ini");

    IniFile ini = new IniFile();
    ini.Load(iniFile);

    // 값 읽기
    string companyName = ini["UI"]["CompanyName"].ToString();
    bool enabled = Convert.ToBoolean(ini["Feature"]["Enabled"].ToString());
}
```

---

## 11. Plugin.xml 등록

### Headless 플러그인 (코드 전용)

```xml
<?xml version="1.0" encoding="utf-8" ?>
<VIZZARDXManager>
  <PluginControls>
    <PluginControl
      Class="MyPlugin.PluginMain"
      AssemblyPath="D:\Plugin\MyPlugin.dll" />
  </PluginControls>
</VIZZARDXManager>
```

### UI 패널 플러그인

```xml
<?xml version="1.0" encoding="utf-8" ?>
<VIZZARDXManager>
  <Plugins GroupTitle="My Plugins" Visible="True">
    <Plugin ID="1" Enable="True"
            ControlName="MyPlugin.MyControl"
            AssemblyPath="D:\Plugin\MyPlugin.dll">
      <Menu Title="My Tool"
            RelationShowControl=""
            ImagePath="D:\Plugin\icon.png"
            MenuButtonImageSize="1" />
      <DockingWindow Title="My Tool Panel"
                     Position="2"
                     Width="500" />
    </Plugin>
  </Plugins>
</VIZZARDXManager>
```

### Position 값 참조

| Position | 위치 |
|----------|------|
| 0 | TOP (상단) |
| 1 | LEFT (좌측) |
| 2 | RIGHT (우측) |
| 3 | BOTTOM (하단) |
| 4 | FLOAT (플로팅) |

---

## 12. 전체 스켈레톤: Headless 플러그인

```csharp
using PluginConnector;
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace MyHeadlessPlugin
{
    public class PluginMain : IEntryConnector
    {
        private IPluginService pluginHost;
        private VIZCore3DX.Core vizcore3dx;
        private DevExpress.XtraBars.Ribbon.RibbonControl ribbon;
        private DevExpress.XtraBars.Docking.DockManager dock;

        // UI
        private DevExpress.XtraBars.Ribbon.RibbonPage pluginPage;
        private DevExpress.XtraBars.BarButtonItem btnOpen;
        private DevExpress.XtraBars.BarButtonItem btnAction;

        public PluginMain() { }

        public PluginMain(IPluginService host) : this()
        {
            pluginHost = host;
            pluginHost.OnInitializedAppEvent += OnAppInit;
            pluginHost.OnModelOpenedEvent += OnModelOpened;
            pluginHost.OnModelClosedEvent += OnModelClosed;
        }

        private void OnAppInit(object sender, EventArgs e)
        {
            ribbon = (DevExpress.XtraBars.Ribbon.RibbonControl)pluginHost.GetRibbonControl();
            dock = (DevExpress.XtraBars.Docking.DockManager)pluginHost.GetDockManager();

            // --- Ribbon Menu ---
            pluginPage = new DevExpress.XtraBars.Ribbon.RibbonPage { Text = "My Plugin" };
            ribbon.Pages.Insert(0, pluginPage);

            var group = new DevExpress.XtraBars.Ribbon.RibbonPageGroup { Text = "Model" };
            pluginPage.Groups.Add(group);

            btnOpen = new DevExpress.XtraBars.BarButtonItem { Caption = "Open" };
            btnOpen.ImageOptions.LargeImage = Properties.Resources.Open_32x32;
            group.ItemLinks.Add(btnOpen);
            btnOpen.ItemClick += BtnOpen_Click;

            var groupAction = new DevExpress.XtraBars.Ribbon.RibbonPageGroup { Text = "Tools" };
            pluginPage.Groups.Add(groupAction);

            btnAction = new DevExpress.XtraBars.BarButtonItem { Caption = "Do Something" };
            btnAction.ImageOptions.LargeImage = Properties.Resources.Action_32x32;
            groupAction.ItemLinks.Add(btnAction);
            btnAction.ItemClick += BtnAction_Click;
        }

        private void OnModelOpened(object sender, EventArgs e)
        {
            vizcore3dx = (VIZCore3DX.Core)pluginHost.GetVIZCore3DX();
        }

        private void OnModelClosed(object sender, EventArgs e)
        {
            vizcore3dx = null;
        }

        private void BtnOpen_Click(object sender, DevExpress.XtraBars.ItemClickEventArgs e)
        {
            var dlg = new OpenFileDialog
            {
                Title = "Open File",
                Filter = "VIZX (*.vizx)|*.vizx"
            };
            if (dlg.ShowDialog() != DialogResult.OK) return;
            pluginHost.OpenDocument(new List<string> { dlg.FileName });
        }

        private void BtnAction_Click(object sender, DevExpress.XtraBars.ItemClickEventArgs e)
        {
            if (vizcore3dx == null) return;

            // 여기에 3D 엔진 API 호출
            vizcore3dx.ActiveView.Camera.Initialize();
        }
    }
}
```

---

## 13. 전체 스켈레톤: UserControl 플러그인

```csharp
using PluginConnector;
using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace MyUIPlugin
{
    public partial class MyPluginControl : UserControl, IEntryConnector
    {
        private IPluginService host;
        private VIZCore3DX.Core vizcore3dx;

        public MyPluginControl()
        {
            InitializeComponent();
        }

        public MyPluginControl(IPluginService host) : this()
        {
            this.host = host;
            host.OnModelOpenedEvent += OnModelOpened;
            host.OnModelClosedEvent += OnModelClosed;
        }

        private void OnModelOpened(object sender, EventArgs e)
        {
            vizcore3dx = (VIZCore3DX.Core)host.GetVIZCore3DX();
            vizcore3dx.Scene.SelectionChanged += OnSelectionChanged;
        }

        private void OnModelClosed(object sender, EventArgs e)
        {
            vizcore3dx = null;
        }

        private void OnSelectionChanged(object sender, VIZCore3DX.NodeEventArgs e)
        {
            // 선택 변경 시 UI 업데이트
            this.BeginInvoke(new Action(() =>
            {
                listBox1.Items.Clear();
                foreach (var node in e.Nodes)
                {
                    listBox1.Items.Add($"{node.Name} (ID:{node.ID})");
                }
            }));
        }

        private void btnOpen_Click(object sender, EventArgs e)
        {
            var dlg = new OpenFileDialog
            {
                Multiselect = true,
                Filter = "VIZX (*.vizx)|*.vizx"
            };
            if (dlg.ShowDialog() != DialogResult.OK) return;
            host.OpenDocument(new List<string>(dlg.FileNames));
        }

        private void btnResetCamera_Click(object sender, EventArgs e)
        {
            if (vizcore3dx == null) return;
            vizcore3dx.ActiveView.Camera.Initialize();
        }
    }
}
```

Plugin.xml 등록:
```xml
<VIZZARDXManager>
  <Plugins GroupTitle="My Plugins" Visible="True">
    <Plugin ID="1" Enable="True"
            ControlName="MyUIPlugin.MyPluginControl"
            AssemblyPath="D:\Plugin\MyUIPlugin.dll">
      <Menu Title="My Tool" RelationShowControl="" ImagePath="" MenuButtonImageSize="0" />
      <DockingWindow Title="My Tool" Position="2" Width="400" />
    </Plugin>
  </Plugins>
</VIZZARDXManager>
```

---

## 참고 문서

| 문서 | 경로 | 내용 |
|------|------|------|
| VIZCore3DX.Core API | `D:\DLLs\VIZCore3DX.Core\VIZCore3DX.Core-API.md` | 3D 엔진 전체 API |
| VIZCore3DX.NET API | `D:\DLLs\VIZCore3DX.NET\VIZCore3DX.NET-API.md` | 신버전 WinForms 래퍼 |
| VIZCore3D.NET API | `D:\DLLs\VIZCore3D.NET\VIZCore3D.NET-API.md` | 레거시 WinForms 래퍼 |
| PluginConnector API | `D:\DLLs\VIZZARDX.Plugin\PluginConnector-API.md` | 플러그인 인터페이스 |
