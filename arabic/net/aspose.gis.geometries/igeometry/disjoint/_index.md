---
title: "IGeometry.Disjoint"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحدد ما إذا كان هذا الشكل الهندسي منفصلًا عن شكل هندسي محدد"
type: docs
weight: 180
url: /ar/net/aspose.gis.geometries/igeometry/disjoint/
---
## IGeometry.Disjoint method

يحدد ما إذا كانت هذه الهندسة منفصلة عن هندسة محددة.

```csharp
public bool Disjoint(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كانت هذه الهندسة "منفصلة مكانيًا" عن هندسة أخرى. `false` غير ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

هذه الطريقة تختبر ما إذا كانت الهندسات منفصلة وفقًا لمصفوفة تقاطع DE-9IM. أساسًا، تختبر أن هندستين لا تشتركان في أي نقاط. هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "FF*FF****");
```

راجع مواصفة OpenGIS Simple Features لمزيد من التفاصيل حول DE-9IM.

### انظر أيضًا

* method [Intersects](../intersects/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


