# CLAUDE.md 참조 템플릿 — VIZCore3DX.Core.dll

아래 내용을 프로젝트의 CLAUDE.md 에 복사하여 사용하세요.

---

## Shared API Reference

- VIZCore3DX.Core.dll API 문서: `D:\API\VIZCore3DX.Core-API.md` 참조
- Low-level 3D 엔진. 진입점: `new VIZCore3DX.Core()` → 각 Manager 속성으로 기능 접근
- 주요 클래스: Core, View, Node, Scene, Camera, QueryCondition, QueryResult
- 주요 Manager: ViewManager, SelectionManager, ShapeManager, SpaceManager, GridManager, AnimationManager, InterferenceChecker
- Markup: NoteManager, MeasureManager, SectionManager, SnapshotManager, DecalManager, SketchManager
- VIZCore3DX.Core 온라인 문서 (v0.1.18.5): `D:\API\VIZCore3DX.Core-WebDocs.md` 참조
  - 공식 웹 문서 24개 페이지 크롤링 — 141 API 타입 (80 클래스, 16 구조체, 4 인터페이스, 41 열거형)
  - 리플렉션 문서보다 상세한 한국어 설명, 파라미터 의미, 상속 계층 포함
- DLL 새 버전 배포 시 리플렉션 재분석 및 온라인 문서 재크롤링 후 해당 문서 갱신 필요
