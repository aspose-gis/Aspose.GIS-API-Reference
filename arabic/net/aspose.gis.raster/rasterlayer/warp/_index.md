---
title: "RasterLayer.Warp"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة RasterLayer. تشوه طبقة الراستر إلى أخرى"
type: docs
weight: 210
url: /ar/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

يشوه طبقة الراستر إلى أخرى.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الخيارات | WarpOptions | خيارات لإجراء إعادة الإسقاط. |

### قيمة الإرجاع

طبقة الراستر المشوهة.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعامل لا يمكن أن يكون فارغًا. اسم المعامل: options. |
| ArgumentException | نظام الإحداثيات المكانية المصدر غير معروف. |
| InvalidOperationException | الطبقة الأصلية لا يمكن أن تكون WarpRasterLayer أخرى. |

### انظر أيضًا

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


