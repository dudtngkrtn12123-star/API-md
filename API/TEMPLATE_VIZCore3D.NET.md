# CLAUDE.md 참조 템플릿 — VIZCore3D.NET.dll

아래 내용을 프로젝트의 CLAUDE.md 에 복사하여 사용하세요.

---

## Shared API Reference

- VIZCore3D.NET.dll API 문서: `D:\API\VIZCore3D.NET-API.md` 참조
- 레거시 WinForms 래퍼. 진입점: `VIZCore3DControl` (UserControl)을 폼에 배치
- 주요 Manager 속성: View, Model, Object3D, Section, Review, SelectionBox, Setting, License, Frame, Animation, Clash, Drawing2D, Primitive, Print, Projection, ShapeDrawing, TextDrawing, Walkthrough, Panorama, PMI, MeshEdit, Metadata, Language, Structure, GenericData, GeometryUtility
- Object3D 하위: Color, Find, Transform, UDA, Disassembly, GeometryProperty, Group, LockedHidden, Material, Primitivive
- View 하위: XRay, MouseBasedObjectMove, MiniView, ModelComparison, GroupSilhouetteEdge, KeyboardBasedTransform, MarineAxis, MoldLine, Ocean, Sky, Watermark, VertexColor, ScreenAxisRotation, ReferenceAxis, Toolbar, Message
- Aspose.Cells 번들 포함 (Excel 처리용)
- VIZCore3D.NET 온라인 문서 (v2.8.25.1215): `D:\API\VIZCore3D.NET-WebDocs.md` 참조
  - 공식 웹 문서 25개 핵심 클래스 크롤링 — 8개 네임스페이스, ~300 타입
  - 리플렉션 문서보다 상세한 한국어 설명, 메서드별 파라미터 의미 포함
- DLL 새 버전 배포 시 리플렉션 재분석 및 온라인 문서 재크롤링 후 해당 문서 갱신 필요