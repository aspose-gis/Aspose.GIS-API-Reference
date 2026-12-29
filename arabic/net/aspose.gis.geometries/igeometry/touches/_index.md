---
title: "IGeometry.Touches"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحدد ما إذا كان هذا الشكل الهندسي وشكل هندسي محدد يلامسان"
type: docs
weight: 360
url: /ar/net/aspose.gis.geometries/igeometry/touches/
---
## IGeometry.Touches method

يحدد ما إذا كانت هذه الهندسة والهندسة المحددة تلامس بعضها.

```csharp
public bool Touches(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كانت هذه الهندسة "تلامس مكانيًا" هندسة أخرى. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كانت الهندسات تلامس بعضها البعض وفقًا لمصفوفة تقاطع DE-9IM. تلامس هندستان بعضها البعض إذا كان لديهما على الأقل نقطة حد مشتركة، ولكن لا نقاط داخلية. أي: يلامس اثنان من [`LineString`](../../linestring/) بعضها البعض إذا شاركا نقطة نهائية، ولكن لا يشتركان في مقطع، وتلامس مضلعان بعضها البعض إذا شاركا جزءًا من الحلقة الخارجية أو الداخلية، ولكن لا تتداخل داخلاتهما. هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

راجع مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM وعلاقة "التلامس المكاني".

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


