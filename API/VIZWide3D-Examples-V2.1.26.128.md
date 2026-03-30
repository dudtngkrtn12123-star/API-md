# VIZWide3D V2.1.26.128 Examples Guide

> **소스**: [softhills3d/VIZWide3D](https://github.com/softhills3d/VIZWide3D) 공식 예제 코드 기반
> **목적**: API Reference에 포함되지 않은 실전 사용 패턴, 코드 스니펫, UI 통합 가이드
> **관련 문서**: `VIZWide3D_V2.1.26.128_API_Reference.md`

---

## 목차

1. [프로젝트 구조 (예제 기준)](#1-프로젝트-구조-예제-기준)
2. [초기화 보일러플레이트](#2-초기화-보일러플레이트)
3. [모델 파일 관리 패턴](#3-모델-파일-관리-패턴)
4. [카메라 제어 실전 예제](#4-카메라-제어-실전-예제)
5. [뷰 설정 (렌더 모드/조명/투영)](#5-뷰-설정-렌더-모드조명투영)
6. [오브젝트 선택 및 노드 정보](#6-오브젝트-선택-및-노드-정보)
7. [색상 및 투명도 제어](#7-색상-및-투명도-제어)
8. [노드 검색 패턴](#8-노드-검색-패턴)
9. [속성(UDA) 조회 및 활용](#9-속성uda-조회-및-활용)
10. [노트(Note) CRUD 패턴](#10-노트note-crud-패턴)
11. [리뷰 데이터 저장/로드](#11-리뷰-데이터-저장로드)
12. [단면(Section/Clipping) 제어](#12-단면sectionclipping-제어)
13. [애니메이션 시스템](#13-애니메이션-시스템)
14. [경로 그리기 (Path/GPS 변환)](#14-경로-그리기-pathgps-변환)
15. [Configuration 커스터마이징](#15-configuration-커스터마이징)
16. [툴바(Toolbar) 커스터마이징](#16-툴바toolbar-커스터마이징)
17. [컨텍스트 메뉴 커스터마이징](#17-컨텍스트-메뉴-커스터마이징)
18. [유휴 감지 및 라이선스 관리](#18-유휴-감지-및-라이선스-관리)
19. [UI 사이드바 헬퍼 (UISideBar)](#19-ui-사이드바-헬퍼-uisidebar)
20. [리뷰 데이터 JSON 포맷](#20-리뷰-데이터-json-포맷)
21. [API Reference에 없는 추가 API](#21-api-reference에-없는-추가-api)

---

## 1. 프로젝트 구조 (예제 기준)

```
VIZWide3D/
├── index.html                    # 기본 예제 (초기화 + 선택 이벤트)
├── index_file.html               # 파일 열기/닫기/추가
├── index_view.html               # 뷰 설정 (렌더모드, SSAO, 조명, 투영)
├── index_camera.html             # 카메라 방향/줌/매트릭스
├── index_object.html             # 오브젝트 선택/노드 정보
├── index_color.html              # 색상/투명도 변경
├── index_search.html             # 노드 검색 (이름/속성)
├── index_property.html           # UDA 속성 조회/선택
├── index_note.html               # 노트 생성/수정/삭제 (2D/3D/Surface)
├── index_review.html             # 리뷰 JSON 저장/로드
├── index_clipping.html           # 단면 절단 (X/Y/Z/Box/SelectBox)
├── index_animation.html          # 경로 기반 Transform 애니메이션
├── index_drawPath.html           # GPS→3D 좌표 변환 + 경로 그리기
├── index_configuration.html      # Configuration 커스터마이징
├── index_toolbar.html            # 툴바 버튼/서브버튼 추가
├── index_contextmenu.html        # 컨텍스트 메뉴 추가/숨기기
├── index_idleDetector.html       # 유휴 감지 + 라이선스 연결/해제
├── favicon.ico
├── Resource/
│   ├── js/UISideBar.js           # 예제용 사이드바 UI 헬퍼
│   ├── css/UISideBar.css         # 사이드바 스타일
│   └── Review/Data.json          # 리뷰 데이터 샘플 (Note JSON)
├── VIZCore3D/                    # VIZWide3D 코어 라이브러리
│   ├── VIZCore.js                # 메인 모듈
│   ├── lib/jquery/jquery-3.2.1.js
│   ├── lib/shdcore/shdcore.wasm
│   ├── Resource/css/VIZCore.css
│   └── MODEL/                    # 샘플 모델 파일
│       ├── toycar/vizw/toycar_wh.vizw
│       └── sample/model_wh.vizw
└── BackEnd/                      # .NET 백엔드 (별도)
```

### HTML 기본 템플릿

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta charset="utf-8" />
    <title>VIZWebCore :: SOFTHILLS</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no" />

    <!-- jQuery 필수 (V2 의존성) -->
    <script src="VIZCore3D/lib/jquery/jquery-3.2.1.js"></script>

    <!-- VIZCore CSS -->
    <link rel="stylesheet" href="VIZCore3D/Resource/css/VIZCore.css">

    <!-- 예제 사이드바 UI (선택) -->
    <link rel="stylesheet" href="./Resource/css/UISideBar.css">

    <script type="module">
        import VIZ3DCore from "./VIZCore3D/VIZCore.js";
        import { VIZCore } from "./VIZCore3D/VIZCore.js";
        // ... 초기화 코드
    </script>
</head>
<body>
    <div class="VIZWeb_Main">
        <div id="view"></div>
    </div>
</body>
</html>
```

---

## 2. 초기화 보일러플레이트

### 최소 초기화 패턴

```javascript
import VIZ3DCore from "./VIZCore3D/VIZCore.js";
import { VIZCore } from "./VIZCore3D/VIZCore.js";

// 1. 뷰 컨테이너 설정
let view = document.getElementById("view");
view.className = "VIZCore";

// 2. VIZ3DCore 인스턴스 생성
let vizcore = new VIZ3DCore(view);

// 3. 초기화 옵션 정의
let option = {
    event: {
        onConfiguration: () => {
            // (선택) 경로 설정 변경
            // vizcore.Configuration.Default.Path = "./VIZCore3D/";
            // vizcore.Configuration.Default.WebAssembly.Path = "./VIZCore3D/lib/shdcore/shdcore.wasm";
        },
        onBefore: () => {
            // Init 전 호출 (단면 Style 등 사전 설정)
        },
        onInit: () => {
            // 초기화 완료 후 호출
            // ContextMenu, 이벤트 핸들러, 모델 열기 등
            let context = new vizcore.ContextMenu(view, vizcore, VIZCore);
            vizcore.Model.OpenHeader("VIZCore3D/Model/toycar/vizw/toycar_wh.vizw", "Sample", onModelLoadingCompleted);
        }
    }
};

// 4. 초기화 실행
vizcore.Init(option);
```

### 초기화 라이프사이클 순서

```
vizcore.Init(option)
  ├── onConfiguration()     ← 설정 변경 시점 (경로, WebAssembly 등)
  ├── onBefore()            ← Init 전 사전 작업 (단면 스타일 등)
  └── onInit()              ← 초기화 완료 (ContextMenu, 이벤트, 모델 열기)
       └── Model.OpenHeader() → onModelLoadingCompleted(e, loadType)
            ├── HEADER     ← 모델 로딩 완료
            ├── STRUCTURE  ← 구조 정보 로딩 완료
            ├── PROPERTY   ← 속성 로딩 완료
            ├── MATERIAL   ← 재질 로딩 완료
            └── MESH       ← 메시(형상) 로딩 완료 ★ 주로 이 시점에 후처리
```

### 모델 로딩 완료 콜백 패턴

```javascript
let onModelLoadingCompleted = (e, loadType) => {
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.STRUCTURE) {
        console.log("구조 정보 로딩 완료");
        // 구조 기반 작업 (노드 검색, 트리 구성 등)
    }
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.MESH) {
        console.log("메시 로딩 완료");
        // 형상 기반 작업 (애니메이션, 색상 변경 등)
    }
    if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.HEADER) {
        console.log("모델 로딩 완료");
    }
};
```

> **중요**: `onInit`에서 이벤트 핸들러를 등록해야 중복 이벤트 설정을 방지할 수 있습니다.

---

## 3. 모델 파일 관리 패턴

### 파일 열기 / 닫기 / 추가

```javascript
// 파일 열기 (단일)
vizcore.Model.OpenHeader(
    "VIZCore3D/Model/toycar/vizw/toycar_wh.vizw",  // URL
    "Sample",                                        // Key (고유 식별자)
    onModelLoadingCompleted                           // 콜백
);

// 파일 닫기 (전체)
vizcore.Model.Close();

// 파일 추가 (배열)
let models = [];
models.push("VIZCore3D/Model/toycar/vizw/toycar_wh.vizw");
vizcore.Model.AddHeader(models);
```

### 파일 상태 조회

```javascript
// 열린 파일 목록 조회
let files = vizcore.Model.GetOpenFiles();
if (files.length === 0) {
    console.log("열린 파일 없음");
}

// 전체 바운딩박스 조회
let bbox = vizcore.Model.GetBoundBox();
console.log("바운드 박스:", bbox);
```

### 모델 트리 개발자 정보

```javascript
// 모델 트리에 노드 ID 표시 토글
vizcore.ModelTree.Developer(true);   // ID 표시
vizcore.ModelTree.Developer(false);  // ID 숨김

// 모델 트리 탭 프로그래밍적으로 열기
document.getElementById('ModelTreeTab').click();
```

---

## 4. 카메라 제어 실전 예제

### 방향 프리셋

```javascript
// 축 방향
vizcore.View.ViewRightElevation();   // +X
vizcore.View.ViewLeftElevation();    // -X
vizcore.View.ViewBackSection();      // +Y
vizcore.View.ViewFrontSection();     // -Y
vizcore.View.ViewTopPlan();          // +Z
vizcore.View.ViewBottomPlan();       // -Z

// ISO 방향
vizcore.View.ViewISOPlus();          // +ISO
vizcore.View.ViewISOMinus();         // -ISO
```

### 줌 제어

```javascript
vizcore.View.CameraZoomIn(1.0);   // 줌인 (ratio)
vizcore.View.CameraZoomOut(1.0);  // 줌아웃 (ratio)
```

### 카메라 데이터 저장/복원 (Matrix)

```javascript
// 현재 카메라 정보 가져오기
let camera = vizcore.View.GetCameraData();

// Matrix로 카메라 설정
let matrix = [
    -0.7368565242067521, 0.2967320447690597, -0.6074475749734406, 0,
    -0.6760491570395907, -0.32342166353174456, 0.6620845601767283, 0,
    1.450300251031817e-10, 0.8985257487493219, 0.4389208115759255, 0,
    -10.064568224270648, -17.323700294701606, -10.113302018580471, 1
];
let zoom = 1.6031616657031031;

camera.matrix_camera.elements = matrix;
camera.zoom = zoom;

// 카메라 데이터 적용
vizcore.View.SetCameraData(camera);

// 화면 갱신 (3단계)
vizcore.View.UpdateGLWindow();
vizcore.View.ResizeGLWindow();
vizcore.Render();
```

### 피벗 회전 비활성화 (자유 궤도)

```javascript
// 자유 궤도 사용 (Z축 고정 회전 비활성화)
vizcore.View.Control.EnablePivotRotate(false);
```

---

## 5. 뷰 설정 (렌더 모드/조명/투영)

### 렌더 모드 토글

```javascript
// X-ray 모드 전환
let isXray = false;

function toggleXray() {
    isXray = !isXray;
    if (isXray) {
        vizcore.View.SetRenderMode(VIZCore.Enum.RENDER_MODES.Xray);
    } else {
        vizcore.View.SetRenderMode(VIZCore.Enum.RENDER_MODES.Smooth);
    }
}
```

### SSAO / 환경조명

```javascript
// SSAO 토글
vizcore.View.EnableSSAO(true);   // 활성화
vizcore.View.EnableSSAO(false);  // 비활성화

// 환경 조명 토글 (주의: false = 적용, true = 해제)
vizcore.View.EnableEnvironment(false);  // 환경조명 적용
vizcore.View.EnableEnvironment(true);   // 환경조명 해제
```

### 조명 색상 변경

```javascript
const getRandom = (min, max) => Math.random() * (max - min) + min;

vizcore.View.SetLightColor(
    new VIZCore.Color(getRandom(0, 255), getRandom(0, 255), getRandom(0, 255), 255)
);
vizcore.Render();
```

### 투영 모드

```javascript
// 직교(평행) 투영
vizcore.View.SetProjection(VIZCore.Enum.PROJECTION_MODES.Orthographic);

// 원근 투영
vizcore.View.SetProjection(VIZCore.Enum.PROJECTION_MODES.Perspective);

vizcore.Render();
```

### 뷰 초기화 / 전체 맞춤

```javascript
vizcore.View.ResetView();  // 초기 뷰로 복원
vizcore.View.FitAll();     // 모델에 화면 맞춤
```

---

## 6. 오브젝트 선택 및 노드 정보

### 선택 이벤트 등록

```javascript
// onInit 내부에서 등록 (중복 방지)
let selection;

vizcore.Object3D.OnObject3DSelected((event) => {
    if (event.data.id == -1) {
        // 선택 해제 또는 빈 영역 클릭
        selection = undefined;
    } else {
        // 선택됨
        selection = event.data.id;
    }
});
```

### 노드 정보 조회

```javascript
// ID로 노드 정보 반환
if (selection) {
    let node = vizcore.Object3D.FromID(selection);
    console.log("노드 정보:", node);
    // node.id, node.name, node.parentId, node.type 등
}
```

### 이름으로 노드 찾아 선택

```javascript
let keyword = "toycar_wheel";
let nodes = vizcore.Object3D.Find.GetNodeByName(
    keyword,  // 검색 키워드
    true      // true: 완전 일치, false: 부분 일치
);

// 노드 배열로 선택 (add=true: 기존 선택에 추가, event=true: 이벤트 발생)
vizcore.Object3D.SelectByNode(nodes, true, true);
```

### 모델 선택 후 구조 선택 (onMesh 시점)

```javascript
// MESH 로딩 완료 후 프로그래밍적 선택
if (loadType === VIZCore.Enum.CONFIG_KEY.LOADER.COMPLETEDTIME.MESH) {
    let nodes = vizcore.Object3D.Find.GetNodeByName('toycar_assy', true);
    vizcore.Object3D.SelectByNode(nodes, true, false);  // event=false: 이벤트 미발생
}
```

---

## 7. 색상 및 투명도 제어

### 색상 변경 워크플로우

```javascript
// 1. 노드 찾기
let nodes = vizcore.Object3D.Find.GetNodeByName("toycar_axle_assy", true);

// 2. 노드 ID 추출
let nodeIds = nodes.map(n => n.id);

// 3. Body ID로 변환 (색상 제어는 Body 단위)
let bodyIds = vizcore.Object3D.GetBodyIdsByNodeID(nodeIds);

// 4. Body 색상 변경
const getRandom = (min, max) => Math.random() * (max - min) + min;
vizcore.Object3D.Color.SetColorByBodyID(
    bodyIds,
    new VIZCore.Color(getRandom(0, 255), getRandom(0, 255), getRandom(0, 255), 255)
);

// 5. 화면 갱신 (필수!)
vizcore.Render();
```

### 투명도 변경

```javascript
let nodes = vizcore.Object3D.Find.GetNodeByName("toycar_body", true);
let nodeIds = nodes.map(n => n.id);
let bodyIds = vizcore.Object3D.GetBodyIdsByNodeID(nodeIds);

// 투명도 설정 (0~255, 0=완전투명, 255=불투명)
vizcore.Object3D.Color.SetAlpha(bodyIds, 100);
vizcore.Render();
```

### 색상/투명도 초기화

```javascript
// 특정 Body 색상 초기화
vizcore.Object3D.Color.ClearByBodyID(bodyIds);
vizcore.Render();

// 특정 Body 투명도 초기화
vizcore.Object3D.Color.ClearAlpha(bodyIds);
vizcore.Render();

// 전체 색상 초기화
vizcore.Object3D.Color.ClearAll();
```

> **패턴**: 색상/투명도 변경 후 반드시 `vizcore.Render()` 호출이 필요합니다.

---

## 8. 노드 검색 패턴

### QuickSearch (이름 검색)

```javascript
let keyword = 'OBJECT_6153';

// 부분 일치 검색
let nodes = vizcore.Object3D.Find.QuickSearch(keyword, false);

// 완전 일치 검색
let exactNodes = vizcore.Object3D.Find.QuickSearch(keyword, true);

if (nodes !== undefined) {
    for (let i = 0; i < nodes.length; i++) {
        console.log("Node Name:", nodes[i].name);
    }
}
```

### GetNodeByName vs QuickSearch

| 메서드 | 용도 |
|--------|------|
| `Find.GetNodeByName(keyword, fullMatch)` | 이름으로 노드 검색 (노드 배열 반환) |
| `Find.QuickSearch(keyword, fullMatch)` | 빠른 검색 (노드 배열 반환) |

### 속성값으로 노드 ID 검색

```javascript
let propertyValue = '/612RA1001-B';

// 속성 값에 해당하는 노드 ID 배열 반환
let uda_nodeIds = vizcore.Object3D.UDA.GetNodeIDsByValue(propertyValue, true);

if (uda_nodeIds !== undefined) {
    for (let i = 0; i < uda_nodeIds.length; i++) {
        console.log("Node ID:", uda_nodeIds[i]);
    }
}
```

> **주의**: `GetNodeIDsByValue`는 API Reference에 없는 메서드입니다 (예제에서 발견).

---

## 9. 속성(UDA) 조회 및 활용

### 전체 속성 맵 조회

```javascript
// 전체 속성 맵 반환
let mapInfo = vizcore.Object3D.UDA.GetPropertyInfo();
// mapInfo.keyMap      : Key 기준 노드 정렬 맵
// mapInfo.valueMap    : Value 기준 노드 정렬 맵
// mapInfo.keyValueMap : Key+Value 기준 노드 정렬 맵
```

### 특정 노드의 속성 조회

```javascript
let nodes = vizcore.Object3D.Find.GetNodeByName("OBJECT_6153", true);
let nodeId = nodes[0].id;

// 노드의 UDA 속성 반환
let info = vizcore.Object3D.UDA.FromNodeID(nodeId);
console.log("속성:", info);
```

### 속성 기반 객체 선택

```javascript
// KEY="NAME", VALUE="/612RA1001-B" 에 해당하는 개체 선택
vizcore.Object3D.UDA.Select("NAME", "/612RA1001-B");
```

---

## 10. 노트(Note) CRUD 패턴

### Surface Note 생성 (3D 공간 + 화살표)

```javascript
let note = vizcore.Review.Note.NewNoteSurface();

let text = [];
text.push('Surface Note #1');
text.push('Surface Note #2');

// 텍스트 위치와 화살표 위치
note.text.value = text;
note.text.position = new VIZCore.Vector3(10, 10, 10);           // 텍스트 위치
note.drawitem.position.push(new VIZCore.Vector3(10, 0, 0));     // 화살표 대상 위치

// 스타일 설정
note.style.font.size = 10;
note.style.font.color.set(0, 56, 101, 255);                      // RGBA
note.style.border.type = 1;                                       // 0=사각형, 1=둥근사각형
note.style.border.color.set(41, 143, 194, 255);
note.style.background.color.set(255, 255, 255, 200);
note.style.arrow.color.set(255, 0, 0, 255);
note.style.arrow.size = 10;
note.style.line.color.set(0, 0, 0, 255);
note.style.line.thickness = 4;

// 노트 등록 (ID 반환)
let noteId = vizcore.Review.Note.AddNote(note);
vizcore.Render();
```

### 3D Note 생성 (3D 공간 고정)

```javascript
let note = vizcore.Review.Note.NewNote3D();

let text = [];
text.push('3D Note #1');

note.text.value = text;
note.text.position = new VIZCore.Vector3(10, 20, 30);  // 3D 공간 위치

note.style.font.size = 13;
note.style.font.color.set(124, 28, 242, 255);
note.style.border.type = 1;
note.style.border.color.set(41, 143, 194, 255);
note.style.background.color.set(255, 255, 255, 200);

let noteId = vizcore.Review.Note.AddNote(note);
vizcore.Render();
```

### 2D Note 생성 (스크린 좌표 고정)

```javascript
// 2D 노트는 ReviewItem() 팩토리를 사용
let note = vizcore.Main.Data.ReviewItem();
note.itemType = VIZCore.Enum.REVIEW_TYPES.RK_2D_NOTE;

let text = [];
text.push('2D Note #1');
text.push('2D Note #2');

note.text.value = text;
note.text.position = new VIZCore.Vector3(500, 100, 100);  // 스크린 좌표

note.style.font.size = 13;
note.style.font.color.set(13, 65, 6, 255);
note.style.border.type = 1;
note.style.border.color.set(41, 143, 194, 255);
note.style.background.color.set(255, 255, 255, 200);

let noteId = vizcore.Review.Note.AddNote(note);
vizcore.Render();
```

### 노트 수정

```javascript
// ReviewItem 가져오기 (ID로)
let review = vizcore.Review.GetItem(noteId);

// 텍스트 변경
let text = [];
text.push('Changed Note Text');
review.text.value = text;

// 위치 변경 (Surface Note의 경우)
review.text.position = new VIZCore.Vector3(20, 20, 20);
review.drawitem.position.push(new VIZCore.Vector3(10, 0, 0));

// 스타일 변경
review.style.font.size = 15;
review.style.border.type = 0;  // 사각형으로 변경
review.style.background.color.set(243, 245, 219, 200);

vizcore.Render();
```

### 노트 삭제

```javascript
// 개별 삭제
vizcore.Review.Note.DeleteByID(noteId);
vizcore.Render();

// 전체 삭제
vizcore.Review.Note.DeleteAll();
vizcore.Render();
```

### 노트 선택 이벤트

```javascript
// onInit 내부에서 등록
vizcore.Review.Note.OnSelectedEvent((event) => {
    console.log("선택된 노트:", event.data);
});
```

### 노트 타입별 생성 메서드 요약

| 타입 | 팩토리 메서드 | 좌표 시스템 | 화살표 |
|------|---------------|-------------|--------|
| Surface Note | `NewNoteSurface()` | 3D 월드 | O (drawitem.position) |
| 3D Note | `NewNote3D()` | 3D 월드 | X |
| 2D Note | `Main.Data.ReviewItem()` + `RK_2D_NOTE` | 스크린 | X |

---

## 11. 리뷰 데이터 저장/로드

### 리뷰 JSON 내보내기

```javascript
let json = vizcore.Review.ExportJSON();
console.log("Review JSON:", json);
// json을 서버에 저장하거나 다운로드 처리
```

### 리뷰 JSON 불러오기

```javascript
let callback = (result) => {
    console.log("리뷰 로드 완료");
};

// URL에서 리뷰 파일 로드
vizcore.Review.AddByFile("./Resource/Review/Data.json", callback);
```

---

## 12. 단면(Section/Clipping) 제어

### 단면 생성

```javascript
// 축 단면
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.X);  // X축
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.Y);  // Y축
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.Z);  // Z축

// 박스 단면
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.BOX);

// 선택 상자 단면 (사전에 모델 선택 필요)
vizcore.Section.Create(VIZCore.Enum.CLIPPING_MODES.SELECTBOX);
```

### 단면 조작

```javascript
// 방향 전환
vizcore.Section.Inverse();

// 단면 보이기/숨기기
let sectionId = vizcore.Section.GetClipping();
let isVisible = vizcore.Section.GetShow(sectionId);
vizcore.Section.SetShow(sectionId, !isVisible);

// 단면 제거
vizcore.Section.Clear();

// 단면 ID 조회
let clippedId = vizcore.Section.GetClipping();
```

### 단면 스타일 사전 설정 (onBefore에서)

```javascript
let onBefore = () => {
    // 단면 색상 (반투명 빨강)
    vizcore.Main.Configuration.Section.Style.Color = new VIZCore.Color(255, 0, 0, 180);
    // 단면 라인 색상
    vizcore.Main.Configuration.Section.Style.LineColor = new VIZCore.Color(0, 255, 0, 255);
};
```

### 단면 색상 런타임 변경

```javascript
const getRandom = (min, max) => Math.random() * (max - min) + min;

vizcore.Main.Configuration.Section.Style.Color =
    new VIZCore.Color(getRandom(0, 255), getRandom(0, 255), getRandom(0, 255), getRandom(0, 255));
vizcore.Main.Configuration.Section.Style.LineColor =
    new VIZCore.Color(getRandom(0, 255), getRandom(0, 255), getRandom(0, 255), getRandom(0, 255));
vizcore.Render();
// 주의: 색상 변경 후 단면을 재생성해야 적용됨
```

> **API Reference에 없는 메서드**: `Section.GetClipping()`, `Section.GetShow(id)`, `Section.SetShow(id, visible)`

---

## 13. 애니메이션 시스템

### Transform 애니메이션 (경로 기반 이동)

```javascript
// 이동 경로 정의
let path = [
    { x: 0, y: 0, z: 0 },
    { x: -100, y: 0, z: 0 },
    { x: -100, y: 100, z: 0 },
    { x: 0, y: 100, z: 0 },
];

// Vector3 변환
let pathToVector = path.map(p => new VIZCore.Vector3(p.x, p.y, p.z));

// 이동 방향 각도 계산
let angle = [];
for (let i = 0; i < pathToVector.length; i++) {
    let nextIdx = (i === pathToVector.length - 1) ? 0 : i + 1;
    let dir = new VIZCore.Vector3().subVectors(
        new VIZCore.Vector3().copy(pathToVector[i]),
        new VIZCore.Vector3().copy(pathToVector[nextIdx])
    );
    angle.push(dir.get2DAngle() * 180.0 / Math.PI);
}
```

### 애니메이션 아이템 추가 함수

```javascript
function addAnimItem(keyRoot, key, ids, duration, start, end, rotateStart, rotateEnd, next) {
    let item = vizcore.Main.Animation.GetAnimationItem();

    item.keyRoot = "key" + keyRoot;
    item.key = "key" + key;
    item.object = ids;                    // 대상 오브젝트 ID 배열
    item.duration = duration;             // 재생 시간 (ms)

    // 시작/종료 위치
    item.start.tx = start.x;  item.start.ty = start.y;  item.start.tz = start.z;
    item.end.tx = end.x;      item.end.ty = end.y;      item.end.tz = end.z;

    // 시작/종료 회전
    item.start.ax = rotateStart.x;  item.start.ay = rotateStart.y;  item.start.az = rotateStart.z;
    item.end.ax = rotateEnd.x;      item.end.ay = rotateEnd.y;      item.end.az = rotateEnd.z;

    // 중심점 (기본 0)
    item.start.cx = 0;  item.start.cy = 0;  item.start.cz = 0;
    item.end.cx = 0;    item.end.cy = 0;    item.end.cz = 0;

    // 연계 애니메이션
    let arrNext = next.map(n => "key" + n);
    item.next = arrNext;

    vizcore.Main.Animation.SetAnimationItem(item);
}
```

### 애니메이션 실행 패턴 (이동 + 회전 교차)

```javascript
function startAnimation() {
    // 대상 노드 찾기
    let node = vizcore.Object3D.Find.GetNodeByName('toycar', true);
    let nodeId = node.map(n => n.id);

    let ki = 0;  // keyIndex

    // 이동 → 회전 → 이동 → 회전 ... 체인 패턴
    addAnimItem(ki, ki+0, nodeId, 8000, path[0], path[1],
        new VIZCore.Vector3(0,0,angle[0]), new VIZCore.Vector3(0,0,angle[0]), [ki+1]);  // 이동
    addAnimItem(ki, ki+1, nodeId, 2000, path[1], path[1],
        new VIZCore.Vector3(0,0,angle[0]), new VIZCore.Vector3(0,0,angle[1]), [ki+2]);  // 회전
    addAnimItem(ki, ki+2, nodeId, 8000, path[1], path[2],
        new VIZCore.Vector3(0,0,angle[1]), new VIZCore.Vector3(0,0,angle[1]), [ki+3]);  // 이동
    // ... 반복

    // 애니메이션 등록 및 시작
    vizcore.Main.Animation.AddAnimationItem_Transform("key0", "", undefined);
    vizcore.Main.Animation.StartAnimation_Transform();
}
```

### 애니메이션 중 화면 갱신

```javascript
// 애니메이션 중 주기적 화면 갱신 (100ms 간격)
setInterval(() => {
    vizcore.Draw();
    vizcore.Resize();
    vizcore.Render();
}, 100);
```

### 애니메이션 반복 재생

```javascript
// 총 재생 시간 후 재시작
setInterval(() => {
    startAnimation();
}, 40000);  // interval = 애니메이션 총 재생시간
```

> **API Reference에 없는 핵심 API**:
> - `vizcore.Main.Animation.GetAnimationItem()` - 애니메이션 아이템 팩토리
> - `vizcore.Main.Animation.SetAnimationItem(item)` - 아이템 등록
> - `vizcore.Main.Animation.AddAnimationItem_Transform(key, "", undefined)` - Transform 애니메이션 등록
> - `vizcore.Main.Animation.StartAnimation_Transform()` - Transform 애니메이션 시작
> - `VIZCore.Vector3.get2DAngle()` - 2D 각도 반환
> - `VIZCore.Vector3.subVectors(a, b)` - 벡터 뺄셈
> - `VIZCore.Vector3.copy(v)` - 벡터 복사

---

## 14. 경로 그리기 (Path/GPS 변환)

### GPS 좌표계 변환 (위경도 → 3D)

```javascript
// Coordinate 객체 생성
let coordinate = new vizcore.Coordinate();

// GPS 기준점 설정 (위경도 위치와 3D 좌표의 매핑)
// setStandardValue(lat1, lon1, x1, y1, lat2, lon2, x2, y2)
coordinate.setStandardValue(0, 0, 0, 0, 50, 50, 50, 50);

// 위경도 → 3D 좌표 변환
let sampleGPS = [
    { lon: -4.0, lat: -30.0 },
    { lon: -26.0, lat: -30.0 },
    { lon: -26.0, lat: 20.0 },
    { lon: -4.0, lat: 20.0 },
];

let path = [];
for (let i = 0; i < sampleGPS.length; i++) {
    let pos = coordinate.toCartesian(sampleGPS[i].lat, sampleGPS[i].lon);
    pos.z = 0;  // 고도 설정
    path.push(pos);
}
```

### PATH 리뷰 아이템으로 경로 그리기

```javascript
// PATH 타입의 리뷰 아이템 생성
let review = vizcore.Main.Data.ReviewItem();
review.itemType = VIZCore.Enum.REVIEW_TYPES.RK_PATH;

// 스타일
review.style.line.color.set(255, 0, 0, 255);
review.style.line.thickness = 3;

// 폐곡선 경로 아이템 생성 함수
let pathItem = (start, end) => ({
    start: new VIZCore.Vector3().copy(start),
    end: new VIZCore.Vector3().copy(end),
    drawType: VIZCore.Enum.LINE_TYPES.SOLID
});

// 폐곡선 생성 (마지막 → 처음 연결)
for (let i = 0; i < path.length; i++) {
    if (i === 0) {
        review.drawitem.position.push(pathItem(path[path.length - 1], path[i]));
    } else {
        review.drawitem.position.push(pathItem(path[i - 1], path[i]));
    }
}

// 경로 추가
vizcore.Review.Note.AddNote(review);
vizcore.Draw();
```

> **API Reference에 없는 핵심 API**:
> - `vizcore.Coordinate()` - GPS 좌표 변환 유틸리티
> - `coordinate.setStandardValue(lat1, lon1, x1, y1, lat2, lon2, x2, y2)` - 기준점 설정
> - `coordinate.toCartesian(lat, lon)` - 위경도 → 3D 변환
> - `VIZCore.Enum.REVIEW_TYPES.RK_PATH` - 경로 리뷰 타입
> - `VIZCore.Enum.LINE_TYPES.SOLID` - 실선 타입
> - `vizcore.Main.Data.ReviewItem()` - 리뷰 아이템 팩토리

---

## 15. Configuration 커스터마이징

### onConfiguration에서 설정 가능한 항목 (예제 기반)

```javascript
let onConfiguration = () => {
    // 트리 폰트 사이즈
    vizcore.Main.Configuration.Tree.Style.Font.Size = 20;

    // 선택 가시화 모드 (BOUNDBOX로 변경)
    vizcore.Main.Configuration.Model.Selection.Mode = VIZCore.Enum.SelectionVisibleMode.BOUNDBOX;

    // 선택 색상
    vizcore.Main.Configuration.Model.Selection.Color = new VIZCore.Color(0, 200, 0, 150);

    // 선택 라인 색상
    vizcore.Main.Configuration.Model.Selection.LineColor = new VIZCore.Color(255, 200, 0, 255);

    // 선택 라인 굵기
    vizcore.Main.Configuration.Model.Selection.Thickness = 5;
};
```

### onBefore에서 설정 가능한 항목

```javascript
let onBefore = () => {
    // 단면 색상 설정 (단면 생성 전 사전 설정)
    vizcore.Main.Configuration.Section.Style.Color = new VIZCore.Color(255, 0, 0, 180);
    vizcore.Main.Configuration.Section.Style.LineColor = new VIZCore.Color(0, 255, 0, 255);
};
```

> **API Reference에 없는 Configuration 속성**:
> - `Main.Configuration.Tree.Style.Font.Size` - 트리 폰트 크기
> - `Main.Configuration.Model.Selection.LineColor` - 선택 라인 색상
> - `Main.Configuration.Model.Selection.Thickness` - 선택 라인 굵기
> - `Main.Configuration.Section.Style.Color` - 단면 색상
> - `Main.Configuration.Section.Style.LineColor` - 단면 라인 색상

---

## 16. 툴바(Toolbar) 커스터마이징

### 툴바 가져오기 및 표시

```javascript
let toolbar = vizcore.UIElement.GetToolbar();
toolbar.Show(true);
```

### 버튼 추가

```javascript
let cbClickHandler = () => {
    let statusbar = vizcore.UIElement.GetStatusbar();
    statusbar.SetMessage("버튼 클릭됨", true, vizcore.UIElement.Enum.STATUS_TYPE.NORMAL);
};

// 버튼 오브젝트 생성
let button = vizcore.UIElement.GetObject(vizcore.UIElement.Enum.OBJECT_TYPE.BUTTON);
button.id = "myButton";
button.text = "버튼 툴팁";
button.status.check = false;
button.icon.normal = "data:image/png;base64,...";  // Base64 아이콘 이미지
button.event.click = cbClickHandler;

// 툴바에 추가
toolbar.Add([button]);
```

### 서브 버튼 추가

```javascript
// 메인 버튼 생성 (서브 버튼 포함)
let mainButton = vizcore.UIElement.GetObject(vizcore.UIElement.Enum.OBJECT_TYPE.BUTTON);
mainButton.id = "mainButton";
mainButton.text = "메인 버튼";
mainButton.icon.normal = "data:image/png;base64,...";
mainButton.subButton = [subButton];  // 서브 버튼 배열

toolbar.Add([mainButton]);

// 기존 메인 버튼에 서브 버튼 추가
toolbar.AddSub(
    "mainButton",    // 상위 버튼 ID
    [subButton],     // 추가할 서브 버튼 배열
    1                // 삽입 위치 인덱스 (기본: 마지막)
);
```

### 버튼 보이기/숨기기

```javascript
let button = toolbar.GetMenuById('myButton');
if (button) {
    toolbar.SetVisibleButton(button.id, false);  // 숨기기
    toolbar.SetVisibleButton(button.id, true);   // 보이기
}
```

### 리본바에 탭 추가

```javascript
let ui = vizcore.UIElement;
let ribbonbar = ui.GetRibbonbar();

// 버튼 생성
let button = ui.GetObject(ui.Enum.OBJECT_TYPE.BUTTON);
button.id = "connectBtn";
button.text = "Connect";
button.event.click = () => { vizcore.Connect(); };

// 그룹 생성
let group = ui.GetObject(ui.Enum.OBJECT_TYPE.GROUP);
group.id = "serverGroup";
group.text = "Server";
group.style.size = ui.Enum.OBJECT_SIZE.SMALL;
group.buttons = [button];

// 탭 생성
let tab = ui.GetObject(ui.Enum.OBJECT_TYPE.TAB);
tab.id = "licenseTab";
tab.text = "License";
tab.groups = [group];

// 리본바 앞에 탭 추가
ribbonbar.AddInsertTab(tab);
```

> **API Reference에 없는 UIElement API**:
> - `vizcore.UIElement.GetToolbar()` - 툴바 객체
> - `vizcore.UIElement.GetRibbonbar()` - 리본바 객체
> - `vizcore.UIElement.GetStatusbar()` - 스테이터스바 객체
> - `vizcore.UIElement.GetObject(type)` - UI 오브젝트 팩토리
> - `vizcore.UIElement.Enum.OBJECT_TYPE.BUTTON` - 버튼 타입
> - `vizcore.UIElement.Enum.OBJECT_TYPE.GROUP` - 그룹 타입
> - `vizcore.UIElement.Enum.OBJECT_TYPE.TAB` - 탭 타입
> - `vizcore.UIElement.Enum.OBJECT_SIZE.SMALL` - 소형 크기
> - `vizcore.UIElement.Enum.STATUS_TYPE.NORMAL` - 일반 상태
> - `toolbar.Add([buttons])` - 버튼 추가
> - `toolbar.AddSub(parentId, [buttons], index)` - 서브 버튼 추가
> - `toolbar.GetMenuById(id)` - ID로 버튼 조회
> - `toolbar.SetVisibleButton(id, visible)` - 버튼 가시성
> - `toolbar.Show(visible)` - 툴바 표시
> - `statusbar.SetMessage(text, visible, type)` - 메시지 표시
> - `ribbonbar.AddInsertTab(tab)` - 탭 앞쪽 삽입

---

## 17. 컨텍스트 메뉴 커스터마이징

### 컨텍스트 메뉴 초기화

```javascript
// onInit에서 생성
let context = new vizcore.ContextMenu(view, vizcore, VIZCore);
```

### 메뉴 추가

```javascript
let cbMenuAction = () => {
    let statusbar = vizcore.UIElement.GetStatusbar();
    statusbar.SetMessage("메뉴 클릭됨", true, vizcore.UIElement.Enum.STATUS_TYPE.NORMAL);
};

// 메뉴 오브젝트 생성
let menu = context.GetContextMenuObj();
menu.id = "customMenu";
menu.text = "커스텀 메뉴";
menu.callback = cbMenuAction;

// 메뉴 추가
context.AddContextMenu([menu]);
```

### 메뉴 보이기/숨기기

```javascript
// ID로 특정 메뉴 토글
context.ShowContextMenu("customMenu", true);   // 보이기
context.ShowContextMenu("customMenu", false);  // 숨기기
```

> **API Reference에 없는 ContextMenu API**:
> - `context.GetContextMenuObj()` - 메뉴 오브젝트 팩토리
> - `context.AddContextMenu([menus])` - 메뉴 추가
> - `context.ShowContextMenu(id, visible)` - 메뉴 가시성

---

## 18. 유휴 감지 및 라이선스 관리

### 라이선스 서버 연결/해제

```javascript
// 라이선스 서버 연결
vizcore.Connect();

// 라이선스 서버 연결 해제
vizcore.Disconnect();
```

### 유휴 시간 감지 패턴

```javascript
let idleTime = 0;
let idleLimit = 10;       // 유휴 제한 시간 (초)
let checkInterval = 1000; // 검사 주기 (ms)
let idleTimer = null;

function resetIdleTimer() {
    if (idleTime >= idleLimit) return;  // 이미 초과 시 무시
    idleTime = 0;
}

function startIdleTimer() {
    if (idleTimer !== null) clearInterval(idleTimer);
    idleTime = 0;

    idleTimer = setInterval(() => {
        idleTime++;
        console.log(`Idle time: ${idleTime}초`);

        if (idleTime >= idleLimit) {
            clearInterval(idleTimer);
            idleTimer = null;
            console.log("유휴 시간 초과 - 연결 해제");
            vizcore.Disconnect();
        }
    }, checkInterval);
}

// 사용자 입력 이벤트로 유휴 타이머 리셋
["mousemove", "keydown", "scroll", "click"].forEach(eventType => {
    document.addEventListener(eventType, resetIdleTimer);
});

// onInit에서 시작
startIdleTimer();
```

---

## 19. UI 사이드바 헬퍼 (UISideBar)

예제에서 공통으로 사용하는 사이드바 UI 컴포넌트입니다.

### 사용법

```javascript
import UISideBar from "./Resource/js/UISideBar.js";

let example = new UISideBar(vizcore);
example.Init();                               // 사이드바 초기화 (좌측 150px)
example.AddTitle("예제 제목");                   // 제목 추가
example.AddButton("버튼 텍스트", callbackFn);    // 버튼 추가
```

### 내부 동작

- `.VIZWeb_Main` 컨테이너의 `left`를 `150px`로 설정
- `width`를 `calc(100% - 150px)`로 조정
- `vizcore.Main.Resize()`, `vizcore.View.ResizeGLWindow()`, `vizcore.Render()` 호출
- 사이드바 ID: `{viewID}sideBar`

---

## 20. 리뷰 데이터 JSON 포맷

### Review/Data.json 구조

```json
{
  "note": [
    {
      "id": 0,
      "title": "Surface Note",
      "kind": "RK_SURFACE_NOTE",
      "style": {
        "font": { "size": 12, "color": "#FF000000" },
        "border": { "enable": true, "color": "#FF298FC2" },
        "background": { "enable": true, "color": "#FFFFFFFF" },
        "arrow": { "size": 8, "color": "#FFFF0000" },
        "line": { "thickness": 1, "color": "#FFFFFFFF" },
        "surface": { "color": "#FF000000" }
      },
      "text_position": { "x": -4.33, "y": -33.04, "z": 6.26 },
      "target_position": { "x": -7.53, "y": -26.37, "z": 17.11 }
    },
    {
      "id": 1,
      "title": "3D Note",
      "kind": "RK_3D_NOTE",
      "style": { /* ... */ },
      "text_position": { "x": -28.91, "y": -16.16, "z": 14.89 }
    },
    {
      "id": 2,
      "title": "2D Note",
      "kind": "RK_2D_NOTE",
      "style": { /* ... */ },
      "text_position": { "x": 500, "y": 100, "z": 100 }
    }
  ]
}
```

### 색상 포맷 (JSON)

JSON 내 색상은 `#AARRGGBB` 형식입니다 (Alpha 우선):
- `#FF000000` → RGBA(0, 0, 0, 255) (불투명 검정)
- `#FF298FC2` → RGBA(41, 143, 194, 255)
- `#FFFFFFFF` → RGBA(255, 255, 255, 255)

### kind 값 매핑

| JSON kind | Enum | 설명 |
|-----------|------|------|
| `"RK_SURFACE_NOTE"` | `REVIEW_TYPES.RK_SURFACE_NOTE` (4) | 표면 노트 |
| `"RK_3D_NOTE"` | `REVIEW_TYPES.RK_3D_NOTE` (6) | 3D 노트 |
| `"RK_2D_NOTE"` | `REVIEW_TYPES.RK_2D_NOTE` (5) | 2D 노트 |
| `"RK_PATH"` | `REVIEW_TYPES.RK_PATH` (7) | 경로 |

---

## 21. API Reference에 없는 추가 API

예제 코드에서 발견된, API Reference 문서에 기술되지 않은 API 목록입니다.

### vizcore.Main 하위

| API | 설명 |
|-----|------|
| `vizcore.Main.Data.ReviewItem()` | 리뷰 아이템 팩토리 (2D 노트, PATH 등) |
| `vizcore.Main.Configuration.Tree.Style.Font.Size` | 트리 폰트 크기 |
| `vizcore.Main.Configuration.Model.Selection.LineColor` | 선택 라인 색상 |
| `vizcore.Main.Configuration.Model.Selection.Thickness` | 선택 라인 두께 |
| `vizcore.Main.Configuration.Section.Style.Color` | 단면 색상 |
| `vizcore.Main.Configuration.Section.Style.LineColor` | 단면 라인 색상 |
| `vizcore.Main.GetViewID()` | 뷰 ID 반환 |
| `vizcore.Main.Resize()` | 메인 리사이즈 |

### 애니메이션 관련

| API | 설명 |
|-----|------|
| `vizcore.Main.Animation.GetAnimationItem()` | 애니메이션 아이템 팩토리 |
| `vizcore.Main.Animation.SetAnimationItem(item)` | 아이템 등록 |
| `vizcore.Main.Animation.AddAnimationItem_Transform(key, "", undefined)` | Transform 애니메이션 등록 |
| `vizcore.Main.Animation.StartAnimation_Transform()` | Transform 애니메이션 시작 |

### 좌표 변환

| API | 설명 |
|-----|------|
| `vizcore.Coordinate()` | 좌표 변환 유틸리티 생성자 |
| `coordinate.setStandardValue(lat1, lon1, x1, y1, lat2, lon2, x2, y2)` | GPS 기준점 설정 |
| `coordinate.toCartesian(lat, lon)` | 위경도 → 3D 좌표 변환 |

### UIElement 관련

| API | 설명 |
|-----|------|
| `vizcore.UIElement.GetToolbar()` | 툴바 객체 |
| `vizcore.UIElement.GetRibbonbar()` | 리본바 객체 |
| `vizcore.UIElement.GetStatusbar()` | 스테이터스바 객체 |
| `vizcore.UIElement.GetObject(type)` | UI 오브젝트 팩토리 |
| `vizcore.UIElement.Enum.OBJECT_TYPE.*` | BUTTON, GROUP, TAB |
| `vizcore.UIElement.Enum.OBJECT_SIZE.*` | SMALL 등 |
| `vizcore.UIElement.Enum.STATUS_TYPE.*` | NORMAL 등 |
| `toolbar.Add([buttons])` | 버튼 추가 |
| `toolbar.AddSub(parentId, [buttons], index)` | 서브 버튼 추가 |
| `toolbar.GetMenuById(id)` | ID로 메뉴 조회 |
| `toolbar.SetVisibleButton(id, visible)` | 버튼 가시성 |
| `toolbar.Show(visible)` | 툴바 표시 |
| `statusbar.SetMessage(text, visible, type)` | 상태 메시지 |
| `ribbonbar.AddInsertTab(tab)` | 탭 앞쪽 삽입 |

### ContextMenu 관련

| API | 설명 |
|-----|------|
| `context.GetContextMenuObj()` | 메뉴 오브젝트 팩토리 |
| `context.AddContextMenu([menus])` | 메뉴 추가 |
| `context.ShowContextMenu(id, visible)` | 메뉴 가시성 |

### Section 관련

| API | 설명 |
|-----|------|
| `Section.GetClipping()` | 현재 단면 ID 반환 |
| `Section.GetShow(id)` | 단면 표시 상태 조회 |
| `Section.SetShow(id, visible)` | 단면 표시/숨김 |

### Object3D 관련

| API | 설명 |
|-----|------|
| `Object3D.Find.GetNodeByName(keyword, fullMatch)` | 이름으로 노드 검색 |
| `Object3D.Find.QuickSearch(keyword, fullMatch)` | 빠른 노드 검색 |
| `Object3D.UDA.GetNodeIDsByValue(value, fullMatch)` | 속성값으로 노드 ID 검색 |
| `Object3D.Color.ClearAlpha(bodyIds)` | Body 투명도 초기화 |
| `Object3D.RefreshBBox()` | 바운딩박스 재계산 |

### View 관련

| API | 설명 |
|-----|------|
| `View.UpdateGLWindow()` | GL 윈도우 업데이트 |
| `View.ResizeGLWindow()` | GL 윈도우 리사이즈 |
| `View.OnViewDrawInfoEvent(callback)` | 뷰 드로우 정보 이벤트 |

### VIZCore 값 객체

| API | 설명 |
|-----|------|
| `new VIZCore.Color(r, g, b, a)` | Color 생성자 |
| `color.set(r, g, b, a)` | Color 값 설정 |
| `new VIZCore.Vector3(x, y, z)` | Vector3 생성자 |
| `vector3.copy(v)` | 벡터 복사 |
| `vector3.subVectors(a, b)` | 벡터 뺄셈 (a - b) |
| `vector3.get2DAngle()` | 2D 각도 (라디안) |

### 모델 트리

| API | 설명 |
|-----|------|
| `vizcore.ModelTree.Developer(onoff)` | 개발자 정보(ID) 표시 토글 |

### 라이선스

| API | 설명 |
|-----|------|
| `vizcore.Connect()` | 라이선스 서버 연결 |
| `vizcore.Disconnect()` | 라이선스 서버 연결 해제 |

### 열거형 추가

| Enum | 설명 |
|------|------|
| `VIZCore.Enum.LINE_TYPES.SOLID` | 실선 타입 |
| `VIZCore.Enum.REVIEW_TYPES.RK_PATH` (7) | 경로 리뷰 타입 |

---

> **참고**: 이 문서는 [softhills3d/VIZWide3D](https://github.com/softhills3d/VIZWide3D) 공식 예제 코드를 분석하여 작성되었습니다. 예제에서 사용된 API 중 일부는 내부 구현에 따라 변경될 수 있습니다.
