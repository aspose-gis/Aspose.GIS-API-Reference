---
title: "GeographicDatum.GeographicDatum"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "منشئ GeographicDatum. ينشئ نسخة جديدة"
type: docs
weight: 10
url: /ar/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

ينشئ نسخة جديدة.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | String | اسم هذا النظام. |
| البيضاوي | Ellipsoid | البيضاوي لهذا النظام. لا يمكن أن يكون فارغًا. |
| toWgs84Parameters | BursaWolfParameters | المعلمات التي يمكن إعطاؤها لصيغة بُرسا وولف، لتحويل الإحداثيات في هذا النظام إلى إحداثيات في نظام WGS84. إذا كان هذا النظام قريبًا من WGS84 ولا يلزم تحويل، مرّر معلمات بُرسا وولف بجميع القيم مساوية للصفر. إذا كانت القيمة null، سيتم تعيين ToWgs84 إلى معلمات [`IsNull`](../../bursawolfparameters/isnull/). |
| معرف | معرف | معرّف هذا datum. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الـ ellipsoid هو null. |

### انظر أيضًا

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


