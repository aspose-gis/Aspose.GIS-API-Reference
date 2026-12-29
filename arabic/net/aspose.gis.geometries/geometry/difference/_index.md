---
title: "Geometry.Difference"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تطرح Geometry محددًا من هذا Geometry"
type: docs
weight: 180
url: /ar/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

يطرح هندسة محددة من هذه الهندسة.

```csharp
public IGeometry Difference(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل هندسي للطرح. |

### قيمة الإرجاع

شكل هندسي يمثل الفرق بين هذا الـ Geometry ومعامل. يحتوي الـ Geometry الناتج على مجموعة نقاط موجودة في هذا الـ Geometry ولكنها غير موجودة في المعامل.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | *other* هو null. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


