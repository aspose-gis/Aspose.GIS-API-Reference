---
title: "IGeometry.CoveredBy"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. يحدد ما إذا كان هذا الشكل مغطى بواسطة شكل محدد"
type: docs
weight: 140
url: /ar/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

يحدد ما إذا كانت هذه الهندسة مغطاة بواسطة هندسة محددة.

```csharp
public bool CoveredBy(IGeometry other)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| آخر | IGeometry | شكل. |

### قيمة الإرجاع

`true` إذا كان هذا الشكل الهندسي "مغطى مكانيًا" بواسطة شكل هندسي آخر. `false` خلاف ذلك.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | أحد الأشكال غير صالح بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) للأشكال غير متكافئ. يمكنك استخدام [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) لتحويل الأشكال إلى نفس نظام الإسناد المكاني. |

## ملاحظات

تختبر هذه الطريقة ما إذا كان شكل هندسي مغطى بآخر من حيث مصفوفة تقاطع DE-9IM. هذه الطريقة مكافئة لـ:

```csharp
other.Covers(this);
```

### انظر أيضًا

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


