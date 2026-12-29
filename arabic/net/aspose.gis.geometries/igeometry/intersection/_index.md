---
title: "IGeometry.Intersection"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تبني تقاطعًا بين هذا الشكل الهندسي وشكل هندسي محدد"
type: docs
weight: 260
url: /ar/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

يبني تقاطعًا بين هذه الهندسة والهندسة المحددة.

```csharp
public IGeometry Intersection(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | هندسة لحساب التقاطع معها. |

### قيمة الإرجاع

هندسة تمثل تقاطع هذه الهندسة ومعطى. الهندسة الناتجة تحتوي على مجموعة نقاط موجودة في كل من هذه الهندسة والمعطى.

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


