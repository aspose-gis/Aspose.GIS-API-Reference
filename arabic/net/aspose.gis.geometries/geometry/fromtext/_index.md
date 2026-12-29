---
title: "Geometry.FromText"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تُنشئ هندسة من تمثيل WellKnown Text الخاص بها"
type: docs
weight: 480
url: /ar/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

ينشئ هندسة من تمثيلها النصي المعروف (Well-Known Text).

```csharp
public static IGeometry FromText(string wkt)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| wkt | String | تمثيل Well-Known Text لهندسة. |

### قيمة الإرجاع

هندسة ممثلة بالمعطى.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعطى فارغ. |
| NotSupportedException | المعطى يمثل هندسة من نوع غير مدعوم. |
| FormatException | المعامل غير صالح Well-Known Text. |

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

ينشئ هندسة من تمثيلها النصي المعروف (Well-Known Text).

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| wkt | String | تمثيل Well-Known Text لهندسة. |
| spatialReferenceSystem | SpatialReferenceSystem | نظام الإسناد المكاني سيتم تعيينه إلى الـ Geometry. |

### قيمة الإرجاع

هندسة ممثلة بالمعطى.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعطى فارغ. |
| NotSupportedException | المعطى يمثل هندسة من نوع غير مدعوم. |
| FormatException | المعامل غير صالح Well-Known Text. |

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


