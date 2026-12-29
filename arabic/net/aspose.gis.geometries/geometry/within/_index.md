---
title: "Geometry.Within"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تحدد ما إذا كان هذا الشكل الهندسي داخل نطاق محدد"
type: docs
weight: 450
url: /ar/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

يحدد ما إذا كانت هذه الهندسة داخل نطاق محدد.

```csharp
public bool Within(Extent extent)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| مدى | مدى | المدى. |

### قيمة الإرجاع

`true` إذا كان هذا الشكل الهندسي داخل النطاق؛ `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

يحدد ما إذا كانت هذه الهندسة داخل هندسة محددة.

```csharp
public bool Within(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كان هذا الشكل الهندسي "موجودًا مكانيًا" داخل شكل هندسي آخر. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كان شكل هندسي داخل آخر من حيث مصفوفة تقاطع DE-9IM. يكون الشكل الهندسي داخل آخر إذا كان الشكل الهندسي الآخر يحتوي على كل نقطة من الشكل الهندسي وتتقاطع داخليات الأشكال. هذه الطريقة تعادل:

```csharp
this.Relate(other, "T*F**F***");
```

انظر مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM وعلاقة "الموجود مكانيًا".

### انظر أيضًا

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


