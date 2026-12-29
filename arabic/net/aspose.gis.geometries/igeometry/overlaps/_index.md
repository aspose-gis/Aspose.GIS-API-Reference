---
title: "IGeometry.Overlaps"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. يحدد ما إذا كان هذا الشكل يتداخل مع شكل محدد"
type: docs
weight: 280
url: /ar/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كانت الأشكال تتقاطع وفقًا لمصفوفة تقاطع DE-9IM. يتقاطع شكلان إذا كان لديهما بعض النقاط الداخلية المشتركة ولكن ليس كلها، وتكون تقاطع الأشكال ذات البعد نفسه كالأشكال نفسها. بالنسبة إلى شكلين من نوع Point أو شكلين من نوع Surface تكون هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "T*T***T**");
```

بالنسبة إلى شكلين من نوع Line تكون هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "1*T***T**");
```

بالنسبة إلى شكلين لا يتساويان في [`Dimension`](../dimension/) هذه الطريقة دائمًا تُعيد `false`. راجع مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM وعلاقة \"spatially overlaps\".

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


