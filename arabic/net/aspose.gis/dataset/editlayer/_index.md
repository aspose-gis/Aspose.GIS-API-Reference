---
title: "Dataset.EditLayer"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Dataset. تفتح الطبقة بالاسم المحدد للتعديل"
type: docs
weight: 90
url: /ar/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

يفتح الطبقة بالاسم المحدد للتحرير.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | String | اسم الطبقة للتعديل. |
| الخيارات | DriverOptions | خيارات الفتح. |
| spatialReferenceSystem | SpatialReferenceSystem | نظام الإحداثيات المكاني للأشكال الهندسية الجديدة. |

### قيمة الإرجاع

الطبقة المفتوحة للتحرير.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentException | الطبقة ذات الاسم المحدد غير موجودة؛ كائن Options له نوع غير صحيح لهذا مجموعة البيانات. |
| ArgumentException | كائن Options له نوع غير صحيح لهذا مجموعة البيانات. |
| ArgumentNullException | الاسم هو `null`. |
| [GisException](../../gisexception/) | خطأ في قراءة العنصر من الطبقة. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


