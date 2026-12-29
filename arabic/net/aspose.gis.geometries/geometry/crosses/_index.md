---
title: "Geometry.Crosses"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تحدد ما إذا كانت هذه الهندسة وهندسة محددة تتقاطع."
type: docs
weight: 170
url: /ar/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

يحدد ما إذا كانت هذه الهندسة وهندسة محددة تتقاطع.

```csharp
public bool Crosses(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كانت هذه الهندسة \"تتقاطع مكانيًا\" مع هندسة أخرى. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

هذه الطريقة تختبر ما إذا كانت الهندسات تتقاطع وفقًا لمصفوفة تقاطع DE-9IM. تتقاطع هندستان إذا كان لديهما بعض نقاط الداخل المشتركة ولكن ليس جميعها، وكان بُعد التقاطع أقل من بُعد إحدى الهندسات على الأقل. أي أن: اثنان من [`LineString`](../../linestring/) يتقاطعان إذا شكلا حرف \"X\"، ويتقاطع `LineString` مع [`Polygon`](../../polygon/) إذا مر `LineString` عبر داخل المضلع. راجع مواصفة OpenGIS Simple Features Specification لمزيد من التفاصيل حول DE-9IM وعلاقة \"spatially crosses\".

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


