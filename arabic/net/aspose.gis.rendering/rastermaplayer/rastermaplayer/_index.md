---
title: "RasterMapLayer.RasterMapLayer"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "منشئ RasterMapLayer. إنشاء نسخة جديدة"
type: docs
weight: 10
url: /ar/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

ينشئ نسخة جديدة.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| layer | RasterLayer | طبقة الراستر. |
| مُلوّن | RasterColorizer | Symbolizer لاستخدامه في عرض الطبقة. إذا كان `null`، سيتم استخدام colorizer الافتراضي. |
| keepOpen | Boolean | `true` لترك الطبقة مفتوحة بعد التخلص من كائن [`VectorMapLayer`](../../vectormaplayer/); وإلا، `false`. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الطبقة هي `null`. |

### انظر أيضًا

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


