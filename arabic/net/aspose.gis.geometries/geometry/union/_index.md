---
title: "Geometry.Union"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. توحد هذا الشكل الهندسي وشكل هندسي محدد"
type: docs
weight: 440
url: /ar/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

يوحد هذه الهندسة والهندسة المحددة.

```csharp
public IGeometry Union(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل هندسي للاتحاد معه. |

### قيمة الإرجاع

شكل هندسي يمثل اتحاد هذا الشكل الهندسي ومعطى. يحتوي الشكل الهندسي الناتج على مجموعة نقاط موجودة في هذا الشكل الهندسي أو في المعطى.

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


