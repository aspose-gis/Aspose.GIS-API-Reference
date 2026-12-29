---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS for .NET API 레퍼런스"
description: "RasterMapLayer 생성자. 새 인스턴스를 생성합니다."
type: docs
weight: 10
url: /ko/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

새 인스턴스를 생성합니다.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 레이어 | RasterLayer | 래스터 레이어. |
| 컬러라이저 | RasterColorizer | 레이어를 렌더링하는 데 사용할 Symbolizer. `null`인 경우 기본 컬러라이저가 사용됩니다. |
| keepOpen | Boolean | `true`는 [`VectorMapLayer`](../../vectormaplayer/) 객체가 해제된 후 레이어를 열어 둡니다; 그렇지 않으면 `false`입니다. |

### 예외

| 예외 | 조건 |
| --- | --- |
| ArgumentNullException | 레이어가 `null`입니다. |

### 또 보기

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


