---
title: "Map.Render"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "Map 메서드. 맵을 파일에 렌더링합니다."
type: docs
weight: 140
url: /ko/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

지도를 파일로 렌더링합니다.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| outputPath | String | 출력 파일의 경로입니다. |
| 렌더러 | 렌더러 | 사용할 렌더러. |

### 또 보기

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

지도를 파일로 렌더링합니다.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| outputPath | AbstractPath | 출력 파일의 경로입니다. |
| 렌더러 | 렌더러 | 사용할 렌더러. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 모든 인수 `null`. |
| IOException | I/O 오류가 발생했습니다. |
| [GisException](../../../aspose.gis/gisexception/) | GIS 데이터를 처리하거나 읽는 중 오류가 발생했습니다. |

### 또 보기

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)


