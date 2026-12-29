---
title: "IGeometry.SpatiallyEquals"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحدد ما إذا كان هذا الشكل الهندسي متساويًا مكانيًا مع شكل هندسي محدد"
type: docs
weight: 320
url: /ar/net/aspose.gis.geometries/igeometry/spatiallyequals/
---
## IGeometry.SpatiallyEquals method

يحدد ما إذا كانت هذه الهندسة مكانيًا مساوية للهندسة المحددة.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كانت هذه الهندسة "متساوية مكانيًا" مع الهندسة المحددة. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة المساواة من حيث مصفوفة تقاطع DE-9IM. لا تعتمد على ترتيب المكونات (مثل ترتيب الحلقات الداخلية في المضلع)، أو قيم Z و M. أساسًا، تختبر أن الشكلين يشغلان نفس "المساحة" عند إسقاطهما على الفضاء ثنائي الأبعاد. هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "T*F**FFF*");
```

راجع مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM.

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


