---
title: "IGeometry.Covers"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحدد ما إذا كان هذا الشكل الهندسي يغطي شكلًا هندسيًا محددًا"
type: docs
weight: 150
url: /ar/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

يحدد ما إذا كانت هذه الهندسة تغطي هندسة محددة.

```csharp
public bool Covers(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كانت هذه الهندسة "تغطي مكانيًا" هندسة أخرى. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كان شكل هندسي يغطي آخر وفقًا لمصفوفة تقاطع DE-9IM. يغطي شكل هندسي آخر إذا كان يحتوي على كل نقطة من الشكل الهندسي الآخر. هذه الطريقة مشابهة لـ[`SpatiallyContains`](../spatiallycontains/)، لكنها تُعيد `true` في كثير من الأحيان، لأنها لا تميز بين النقاط الداخلية ونقاط الحدود. لذلك، إذا كان الشكل الهندسي A يقع على حد الشكل الهندسي B، فإن [`SpatiallyContains`](../spatiallycontains/) تُعيد `false`، بينما تُعيد هذه الطريقة `true`. هذه الطريقة مكافئة لـ:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### انظر أيضًا

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


