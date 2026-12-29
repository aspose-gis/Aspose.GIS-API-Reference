---
title: "CircularString.Item"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية CircularString. تُعيد أو تُعيّن كائن IPoint في الفهرس المحدد"
type: docs
weight: 90
url: /ar/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

يحصل أو يعيّن الـ [`IPoint`](../../ipoint/) في الفهرس المحدد.

```csharp
public IPoint this[int index] { get; set; }
```

| معامل | الوصف |
| --- | --- |
| الفهرس | الفهرس. |

### Property Value

الـ [`IPoint`](../../ipoint/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | الفهرس خارج النطاق. |
| ArgumentNullException | القيمة هي `null`. |
| ArgumentException | النقطة فارغة. |
| ArgumentException | نظام الإحداثيات [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) لهذا الشكل و [`SpatialReferenceSystem`](../spatialreferencesystem/) للمعامل كلاهما ليسا `null` ولا يتساويان. |

### انظر أيضًا

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


