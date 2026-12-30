---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RasterMapLayer yapıcı. Yeni bir örnek oluşturur."
type: docs
weight: 10
url: /tr/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Yeni bir örnek oluşturur.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| katman | RasterLayer | Raster katmanı. |
| renklendirici | RasterColorizer | Symbolizer to use to render layer. If `null`, default colorizer will be used. |
| keepOpen | Boolean | `true` katmanı, [`VectorMapLayer`](../../vectormaplayer/) nesnesi yok edildikten sonra açık bırakmak için; aksi takdirde `false`. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Katman `null`. |

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


