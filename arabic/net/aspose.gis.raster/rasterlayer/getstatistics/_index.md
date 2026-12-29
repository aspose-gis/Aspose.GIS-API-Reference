---
title: "RasterLayer.GetStatistics"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة RasterLayer. تحسب إحصاءات ملخصية تتضمن العدد والمجموع والمتوسط والحد الأدنى والحد الأقصى"
type: docs
weight: 160
url: /ar/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

احسب إحصاءات ملخصة تتكون من العدد، المجموع، المتوسط، الحد الأدنى، الحد الأقصى.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| bandIndex | Int32 | فهرس النطاق. يبدأ الترقيم من 0. |
| excludeNodataValue | Boolean | يسمح باستبعاد قيم 'nodata'. إذا تم ضبط 'excludeNodataValue' على false، فسيتم اعتبار جميع البكسلات. |

### قيمة الإرجاع

الإحصاءات الملخصية.

### انظر أيضًا

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


