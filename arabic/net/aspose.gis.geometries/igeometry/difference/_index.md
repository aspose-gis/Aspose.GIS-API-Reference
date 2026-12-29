---
title: "IGeometry.Difference"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تطرح شكلًا هندسيًا محددًا من هذا الشكل الهندسي"
type: docs
weight: 170
url: /ar/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


