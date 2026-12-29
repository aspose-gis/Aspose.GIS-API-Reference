---
title: "Geometry.FromBinary"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تنشئ Geometry من تمثيله WellKnown Binary."
type: docs
weight: 470
url: /ar/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

ينشئ هندسة من تمثيلها الثنائي المعروف (Well-Known Binary).

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| wkb | Byte[] | تمثيل Well-Known Binary لشكل هندسي. |

### قيمة الإرجاع

هندسة ممثلة بالمعطى.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعطى فارغ. |
| NotSupportedException | المعطى يمثل هندسة من نوع غير مدعوم. |
| FormatException | المعامل غير صالح Well-Known Binary. |

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

ينشئ هندسة من تمثيلها الثنائي المعروف (Well-Known Binary).

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| wkb | Byte[] | تمثيل Well-Known Binary لشكل هندسي. |
| spatialReferenceSystem | SpatialReferenceSystem | نظام الإسناد المكاني سيتم تعيينه إلى الـ Geometry. |

### قيمة الإرجاع

هندسة ممثلة بالمعطى.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعطى فارغ. |
| NotSupportedException | المعطى يمثل هندسة من نوع غير مدعوم. |
| FormatException | المعامل غير صالح Well-Known Binary. |

## ملاحظات

إذا كان هناك بايتات إضافية بعد الـ Geometry يتم إلقاء استثناء FormatException.

### انظر أيضًا

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


