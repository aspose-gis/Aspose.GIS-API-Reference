---
title: "IGeometry.GetDistanceTo"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحسب الحد الأدنى للمسافة بين هذا الشكل الهندسي وشكل هندسي محدد"
type: docs
weight: 230
url: /ar/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

يحسب الحد الأدنى للمسافة بين هذه الهندسة والهندسة المحددة.

```csharp
public double GetDistanceTo(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل هندسي لإيجاد المسافة إليه. |

### قيمة الإرجاع

إذا لم يكن كلا الـ Geometry غير [`IsEmpty`](../isempty/) - تكون المسافة بين أقرب نقطتين من الـ Geometry. إذا كان أحد الـ Geometry فارغًا يتم إرجاع -1.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


