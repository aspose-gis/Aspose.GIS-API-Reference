---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة SpatialReferenceSystem. إنشاء SRS مسقطة من معلمات مخصصة"
type: docs
weight: 380
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

إنشاء SRS مسقطة من معلمات مخصصة.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| معلمات | ProjectedSpatialReferenceSystemParameters | معلمات لإنشاء منها. |
| معرف | معرف | Identifier، الذي سيتم إرفاقه بـ SRS. إرفاق Identifier لن يغيّر معلمات SRS الأخرى. الأمر متروك لك لضمان توافق Identifier ومعلمات SRS. |

### قيمة الإرجاع

نظام إحداثيات مسقطة جديد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | نظام الإحداثيات الأساسي في المعلمات هو `null`. طريقة الإسقاط في المعلمات هي `null`. |

### انظر أيضًا

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


