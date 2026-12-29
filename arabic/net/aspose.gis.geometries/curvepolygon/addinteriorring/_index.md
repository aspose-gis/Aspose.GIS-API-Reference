---
title: "CurvePolygon.AddInteriorRing"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة CurvePolygon. يضيف حلقة داخلية"
type: docs
weight: 100
url: /ar/net/aspose.gis.geometries/curvepolygon/addinteriorring/
---
## CurvePolygon.AddInteriorRing method

يضيف حلقة داخلية.

```csharp
public void AddInteriorRing(ICurve ring)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| حلقة | ICurve | الحلقة المراد إضافتها. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعامل هو `null`. |
| ArgumentException | نظام الإحداثيات [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) لهذا الشكل و [`SpatialReferenceSystem`](../spatialreferencesystem/) للمعامل كلاهما ليسا `null` ولا يتساويان. |

### انظر أيضًا

* interface [ICurve](../../icurve/)
* class [CurvePolygon](../)
* namespace [Aspose.Gis.Geometries](../../curvepolygon/)
* assembly [Aspose.GIS](../../../)


