---
title: "LocalSpatialReferenceSystem.GetAxis"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة LocalSpatialReferenceSystem. احصل على Axis الذي يصف البُعد"
type: docs
weight: 100
url: /ar/net/aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/
---
## LocalSpatialReferenceSystem.GetAxis method

احصل على [`Axis`](../../axis/) الذي يصف البُعد.

```csharp
public override Axis GetAxis(int dimension)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| dimension | Int32 | عدد الأبعاد. |

### قيمة الإرجاع

المحور الذي يصف البُعد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* أقل من 0 أو أكبر أو يساوي [`DimensionsCount`](../dimensionscount/). |

### انظر أيضًا

* class [Axis](../../axis/)
* class [LocalSpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../localspatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


