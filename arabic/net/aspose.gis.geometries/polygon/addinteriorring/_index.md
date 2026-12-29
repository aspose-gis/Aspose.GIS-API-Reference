---
title: "Polygon.AddInteriorRing"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Polygon. تضيف حلقة داخلية"
type: docs
weight: 90
url: /ar/net/aspose.gis.geometries/polygon/addinteriorring/
---
## Polygon.AddInteriorRing method

يضيف حلقة داخلية.

```csharp
public void AddInteriorRing(ILinearRing ring)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| حلقة | ILinearRing | الحلقة المراد إضافتها. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعامل هو `null`. |
| ArgumentException | نظام الإحداثيات [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) لهذا الشكل و [`SpatialReferenceSystem`](../spatialreferencesystem/) للمعامل كلاهما ليسا `null` ولا يتساويان. |

### انظر أيضًا

* interface [ILinearRing](../../ilinearring/)
* class [Polygon](../)
* namespace [Aspose.Gis.Geometries](../../polygon/)
* assembly [Aspose.GIS](../../../)


