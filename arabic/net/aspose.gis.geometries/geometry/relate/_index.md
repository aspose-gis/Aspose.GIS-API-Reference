---
title: "Geometry.Relate"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تحدد ما إذا كانت مصفوفة تقاطع DE9IM لهذه الهندسة وهندسة محددة تطابق النمط المقدم"
type: docs
weight: 300
url: /ar/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

يحدد ما إذا كانت مصفوفة تقاطع DE-9IM لهذه الهندسة والهندسة المحددة تطابق النمط المقدم.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |
| intersectionPatternMatrix | String | نمط للمطابقة معه. يجب أن تكون سلسلة بطول يساوي 9. كل حرف من السلسلة يمثل البُعد المتوقع لتقاطع: الحرف 0 - بين داخل الهندسات. الحرف 1 - بين داخل هذه الهندسة وحدود هندسة أخرى. الحرف 2 - بين داخل هذه الهندسة وخارج هندسة أخرى. الحرف 3 - بين حدود هذه الهندسة وداخل هندسة أخرى. الحرف 4 - بين حدود الهندسات. الحرف 5 - بين حدود هذه الهندسة وخارج هندسة أخرى. الحرف 6 - بين خارج هذه الهندسة وداخل هندسة أخرى. الحرف 7 - بين خارج هذه الهندسة وحدود هندسة أخرى. الحرف 8 - بين خارج الهندسات. القيم الممكنة لكل حرف هي: * - أي قيمة;F - لا تقاطع;T - أي تقاطع;0 - تقاطع نقطة (مثال: نقطة مشتركة);1 - تقاطع خط (مثال: مقطع خط مشترك);2 - تقاطع مساحة (مثال: جزء مشترك من مضلع); على سبيل المثال، نمط التقاطع \"F0*******\" يعني أنه لا يجب أن يكون هناك تقاطع بين داخل الهندسات، ويجب أن يكون تقاطع حدود الهندسات نقطة. راجع مواصفة OpenGIS Simple Features Specification لمزيد من التفاصيل حول نمط مصفوفة التقاطع. |

### قيمة الإرجاع

`true` إذا كانت مصفوفة التقاطع هذه تطابق النمط؛ `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | *other* هو null. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

هذه الطريقة تُنشئ مصفوفة تقاطع DE-9IM وتطابقها مع النمط. راجع مواصفة OpenGIS Simple Features Specification لمزيد من التفاصيل حول مصفوفة تقاطع DE-9IM.

## أمثلة

الكود التالي:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

سيتحقق مما إذا كانت الهندسات متساوية مكانيًا.

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


