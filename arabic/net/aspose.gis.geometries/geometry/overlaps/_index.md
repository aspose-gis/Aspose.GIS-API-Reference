---
title: "Geometry.Overlaps"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تحدد ما إذا كان هذا الشكل يتقاطع مع شكل محدد"
type: docs
weight: 290
url: /ar/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

يحدد ما إذا كانت هذه الهندسة تتداخل مع الهندسة المحددة.

```csharp
public bool Overlaps(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كان هذا الشكل "يتقاطع مكانيًا" مع شكل آخر. `false` غير ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كانت الأشكال تتقاطع وفقًا لمصفوفة تقاطع DE-9IM. يتقاطع شكلان إذا كان لديهما بعض النقاط الداخلية المشتركة ولكن ليس كلها، وتكون تقاطع الأشكال ذات البعد نفسه كالأشكال نفسها. بالنسبة إلى شكلين من نوع Point أو شكلين من نوع Surface تكون هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "T*T***T**");
```

بالنسبة إلى شكلين من نوع Line تكون هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "1*T***T**");
```

بالنسبة إلى شكلين لا يتساوي بُعدهما [`Dimension`](../../igeometry/dimension/) فإن هذه الطريقة تُعيد دائمًا `false`. راجع مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM وعلاقة "يتقاطع مكانيًا".

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


