---
title: "Geometry.GetDistanceTo"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تحسب الحد الأدنى للمسافة بين هذا الـ Geometry وشكل هندسي محدد"
type: docs
weight: 240
url: /ar/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


