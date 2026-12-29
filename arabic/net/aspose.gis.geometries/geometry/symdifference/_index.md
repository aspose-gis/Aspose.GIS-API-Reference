---
title: "Geometry.SymDifference"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تبني فرقًا متماثلًا بين هذا الشكل الهندسي وشكل هندسي محدد"
type: docs
weight: 380
url: /ar/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

يبني فرقًا متماثلًا بين هذه الهندسة والهندسة المحددة.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل هندسي لحساب الفرق المتماثل معه. |

### قيمة الإرجاع

شكل هندسي يمثل فرقًا متماثلًا بين هذا الشكل الهندسي ومعطى. يحتوي الشكل الهندسي الناتج على مجموعة نقاط موجودة في أحد الشكلين الهندسيين ولكن ليست موجودة في كليهما.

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


