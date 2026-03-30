# PluginConnector.dll API Reference

> 리플렉션 기반 자동 생성 + 소스 코드 분석 보강 (2026-02-17)

## 개요

PluginConnector.dll은 VIZZARDX 호스트 애플리케이션과 플러그인 DLL 간의 통신 계약을 정의하는 라이브러리입니다.
플러그인은 이 DLL의 인터페이스를 구현하여 호스트에 로드됩니다.

- **네임스페이스**: `PluginConnector`
- **공개 타입 수**: 7
- **대상 프레임워크**: .NET Framework 4.8

---

## 플러그인 라이프사이클

```
[호스트 시작]
    │
    ▼
LoadPlugins()
    │  Plugin.xml 읽기
    │  Assembly.LoadFrom(AssemblyPath)
    │  IEntryConnector 인터페이스 확인
    │  생성자(IPluginService) 확인
    ▼
new PluginClass(this)    ← this = FrmMain (IPluginService 구현체)
    │
    │  생성자에서 이벤트 구독:
    │    host.OnInitializedAppEvent += ...
    │    host.OnModelOpenedEvent += ...
    │    host.OnModelClosedEvent += ...
    ▼
OnInitializedAppEvent 발생
    │  호스트 UI 완전 로드 후 발생
    │  이 시점에서:
    │    ribbon = (RibbonControl)host.GetRibbonControl()
    │    dock = (DockManager)host.GetDockManager()
    │    → 리본 메뉴 생성, DockPanel 생성
    ▼
[사용자가 모델 열기]
    │
    ▼
OnModelOpenedEvent 발생
    │  이 시점에서:
    │    vizcore3dx = (VIZCore3DX.Core)host.GetVIZCore3DX()
    │    → 3D 엔진 접근 가능
    ▼
[사용자가 모델 닫기]
    │
    ▼
OnModelClosedEvent 발생
    │  vizcore3dx 무효화
    ▼
[사용자가 새 모델 열기 → OnModelOpenedEvent 반복]
```

---

## 인터페이스

### IEntryConnector

플러그인 진입점 마커 인터페이스. 멤버 없음.

```csharp
public interface IEntryConnector
{
    // 빈 인터페이스 — 호스트가 리플렉션으로 이 인터페이스 구현 여부를 확인
}
```

**호스트 검증 로직** (FrmMain_Plugin.cs):
```csharp
// IEntryConnector 상속 + IPluginService 생성자 파라미터 모두 필수
if (typeObject.GetInterface("PluginConnector.IEntryConnector") != null
    && typeObject.GetConstructor(new Type[] { typeof(IPluginService) }) != null)
{
    PluginContrl = (Control)typeObject.Assembly.CreateInstance(
        typeObject.ToString(), false, BindingFlags.CreateInstance,
        null, new Object[] { this }, null, null);
}
```

---

### IPluginService

호스트(VIZZARDX)가 구현하는 서비스 인터페이스. 플러그인이 호스트 기능에 접근하는 유일한 통로.

```csharp
public interface IPluginService
{
    // === Events ===
    event EventHandler OnInitializedAppEvent;  // 호스트 앱 초기화 완료
    event EventHandler OnModelOpenedEvent;     // 모델 파일 열기 완료
    event EventHandler OnModelClosedEvent;     // 모델 닫기 완료

    // === Methods ===
    Object GetVIZCore3DX();                    // VIZCore3DX.Core 엔진 인스턴스 반환
    Object GetRibbonControl();                 // DevExpress.XtraBars.Ribbon.RibbonControl 반환
    Object GetDockManager();                   // DevExpress.XtraBars.Docking.DockManager 반환
    void   OpenDocument(List<String> files);   // 파일 열기 (Thread-safe, Invoke 처리)
    void   CloseDocument();                    // 현재 모델 닫기 (Thread-safe)
}
```

#### 반환 타입 캐스팅 가이드

| 메서드 | 반환 타입 (object) | 실제 캐스팅 대상 |
|--------|-------------------|-----------------|
| `GetVIZCore3DX()` | `object` | `(VIZCore3DX.Core)` |
| `GetRibbonControl()` | `object` | `(DevExpress.XtraBars.Ribbon.RibbonControl)` |
| `GetDockManager()` | `object` | `(DevExpress.XtraBars.Docking.DockManager)` |

> **주의**: `GetVIZCore3DX()`는 모델이 열리기 전에는 `null`을 반환할 수 있음. 반드시 `OnModelOpenedEvent` 이후에 호출.

---

## 데이터 클래스

### PluginVO

Plugin.xml `<Plugin>` 요소에 대응하는 VO(Value Object). UI 패널 타입 플러그인 설정 정보.

```csharp
public class PluginVO
{
    // 식별
    int    ID             { get; set; }    // 플러그인 고유 ID
    string ControlName    { get; set; }    // 전체 클래스명 (namespace.class)
    string AssemblyPath   { get; set; }    // DLL 파일 절대 경로

    // 메뉴
    string MenuTitle      { get; set; }    // 리본 메뉴 버튼 캡션
    string ImagePath      { get; set; }    // 메뉴 아이콘 이미지 경로
    PluginMenuIconSize MenuButtonImageSize { get; set; }  // 아이콘 크기

    // 도킹 윈도우
    string       WindowTitle  { get; set; }  // DockPanel 제목
    PlugInPosition Position   { get; set; }  // 도킹 위치
    int          Width        { get; set; }  // DockPanel 너비

    // 연관 컨트롤
    List<Int32> RelationShowControl { get; set; }  // 연동 표시할 플러그인 ID 목록

    // 런타임 (호스트가 설정)
    object PluginControl      { get; set; }  // 생성된 Control 인스턴스
    object MenuButtonControl  { get; set; }  // BarCheckItem 인스턴스
    object DockPanel          { get; set; }  // DockPanel 인스턴스
    bool   AppliedWidth       { get; set; }  // 너비 적용 완료 여부
    bool   SetPosition        { get; set; }  // 위치 설정 완료 여부
    string KeyString          { get; set; }  // 고유 키 문자열
}
```

---

### PluginControl

Plugin.xml `<PluginControl>` 요소에 대응. 비-UI(headless) 타입 플러그인 설정 정보.

```csharp
public class PluginControl
{
    string AssemblyPath { get; set; }  // DLL 파일 절대 경로
    string Class        { get; set; }  // 전체 클래스명 (namespace.class)
    object Control      { get; set; }  // 생성된 인스턴스 (런타임)
    object Tag          { get; set; }  // 사용자 정의 태그
}
```

---

## 열거형 (Enums)

### PlugInPosition

DockPanel 도킹 위치. DevExpress DockingStyle에 매핑됨.

| 값 | 이름 | DevExpress 매핑 |
|----|------|-----------------|
| 0 | `TOP` | `DockingStyle.Top` |
| 1 | `LEFT` | `DockingStyle.Left` |
| 2 | `RIGHT` | `DockingStyle.Right` |
| 3 | `BOTTOM` | `DockingStyle.Bottom` |
| 4 | `FLOAT` | `DockingStyle.Float` |

### PluginMenuIconSize

리본 메뉴 아이콘 크기.

| 값 | 이름 | 설명 |
|----|------|------|
| 0 | `SMALL` | `btn.Glyph` (16×16 또는 24×24) |
| 1 | `LARGE` | `btn.LargeGlyph` (32×32) |

### DataType

플러그인 데이터 타입 분류.

| 값 | 이름 |
|----|------|
| 0 | `None` |
| 1 | `UserControl` |
| 2 | `Form` |

---

## Plugin.xml 설정 파일 구조

호스트의 `{실행경로}\Addins\Plugin.xml` 파일로 플러그인을 등록합니다.

### 두 가지 플러그인 등록 방식

#### 1. UI 패널 플러그인 (`<Plugins>` 섹션)

리본 메뉴 버튼 + DockPanel로 표시되는 UserControl 기반 플러그인.
클래스는 `UserControl`을 상속하고 `IEntryConnector`를 구현해야 합니다.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<VIZZARDXManager>
  <Plugins GroupTitle="Plugin Example" Visible="True">
    <Plugin ID="1" Enable="True"
            ControlName="PluginApiTest.PluginApi"
            AssemblyPath="C:\Plugin\PluginApiTest.dll">
      <Menu Title="API Test"
            RelationShowControl=""
            ImagePath="C:\Plugin\PluginApi.png"
            MenuButtonImageSize="0" />
      <DockingWindow Title="API Test Control"
                     Position="2"
                     Width="600" />
    </Plugin>
  </Plugins>
</VIZZARDXManager>
```

#### 2. 코드 전용(headless) 플러그인 (`<PluginControls>` 섹션)

UI 패널 없이 코드로만 동작하는 플러그인. 리본 메뉴 등을 직접 코드에서 생성.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<VIZZARDXManager>
  <PluginControls>
    <PluginControl Class="MCP_SERVER.PluginMain"
                   AssemblyPath="D:\Plugin\MCP_SERVER.dll" />
  </PluginControls>
</VIZZARDXManager>
```

#### 혼합 사용

두 섹션을 하나의 XML에 함께 사용 가능:

```xml
<VIZZARDXManager>
  <Plugins GroupTitle="Plugins" Visible="True">
    <Plugin ID="1" Enable="True" ControlName="..." AssemblyPath="...">
      <Menu Title="..." RelationShowControl="" ImagePath="" MenuButtonImageSize="0" />
      <DockingWindow Title="..." Position="2" Width="400" />
    </Plugin>
  </Plugins>
  <PluginControls>
    <PluginControl Class="..." AssemblyPath="..." />
  </PluginControls>
</VIZZARDXManager>
```

---

## XML 속성 상세

### `<Plugin>` 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `ID` | int | O | 플러그인 고유 식별자 |
| `Enable` | bool | O | 활성화 여부 (False면 무시) |
| `ControlName` | string | O | 네임스페이스 포함 전체 클래스명 |
| `AssemblyPath` | string | O | DLL 절대 경로 (파일 없으면 무시) |

### `<Menu>` 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `Title` | string | O | 리본 메뉴 버튼 텍스트 |
| `RelationShowControl` | string | X | 쉼표 구분 연동 플러그인 ID 목록 |
| `ImagePath` | string | X | 아이콘 이미지 파일 경로 |
| `MenuButtonImageSize` | int | X | 0=SMALL, 1=LARGE (기본 SMALL) |

### `<DockingWindow>` 속성

| 속성 | 타입 | 필수 | 설명 |
|------|------|------|------|
| `Title` | string | O | DockPanel 타이틀바 텍스트 |
| `Position` | int | O | 0=TOP, 1=LEFT, 2=RIGHT, 3=BOTTOM, 4=FLOAT |
| `Width` | int | O | DockPanel 초기 너비 (픽셀) |

---

## 플러그인 구현 패턴 요약

### 패턴 A: UserControl 기반 (UI 패널)

```csharp
public partial class MyPlugin : UserControl, IEntryConnector
{
    private IPluginService host;
    private VIZCore3DX.Core vizcore3dx;

    public MyPlugin() { InitializeComponent(); }

    public MyPlugin(IPluginService host) : this()
    {
        this.host = host;
        host.OnModelOpenedEvent += OnModelOpened;
    }

    private void OnModelOpened(object sender, EventArgs e)
    {
        vizcore3dx = (VIZCore3DX.Core)host.GetVIZCore3DX();
    }
}
```

### 패턴 B: 코드 전용 (Headless)

```csharp
public class MyPlugin : IEntryConnector
{
    private IPluginService host;
    private VIZCore3DX.Core vizcore3dx;
    private DevExpress.XtraBars.Ribbon.RibbonControl ribbon;
    private DevExpress.XtraBars.Docking.DockManager dock;

    public MyPlugin() { }

    public MyPlugin(IPluginService host) : this()
    {
        this.host = host;
        host.OnInitializedAppEvent += OnAppInit;
        host.OnModelOpenedEvent += OnModelOpened;
    }

    private void OnAppInit(object sender, EventArgs e)
    {
        ribbon = (DevExpress.XtraBars.Ribbon.RibbonControl)host.GetRibbonControl();
        dock = (DevExpress.XtraBars.Docking.DockManager)host.GetDockManager();
        // 리본 메뉴, DockPanel 생성
    }

    private void OnModelOpened(object sender, EventArgs e)
    {
        vizcore3dx = (VIZCore3DX.Core)host.GetVIZCore3DX();
    }
}
```

---

## 참고

- 호스트 구현체: `VIZZARDX.FrmMain` (RibbonForm, IPluginService 구현)
- DevExpress 버전: Ribbon + Docking 컨트롤 사용
- VIZCore3DX.Core API 문서: `D:\API\VIZCore3DX.Core-API.md` 참조
