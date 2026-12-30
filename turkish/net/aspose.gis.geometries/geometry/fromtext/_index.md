---
title: "Geometry.FromText"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bir geometriyi WellKnown Text temsili üzerinden oluşturur."
type: docs
weight: 480
url: /tr/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Bir geometriyi Well-Known Text temsilinden oluşturur.

```csharp
public static IGeometry FromText(string wkt)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| wkt | String | Bir geometrinin Well-Known Text temsili. |

### Dönüş Değeri

Argüman tarafından temsil edilen bir geometri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |
| NotSupportedException | Argüman desteklenmeyen bir tipte bir geometriyi temsil ediyor. |
| FormatException | Argüman geçerli bir Well-Known Text değil. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Bir geometriyi Well-Known Text temsilinden oluşturur.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| wkt | String | Bir geometrinin Well-Known Text temsili. |
| spatialReferenceSystem | SpatialReferenceSystem | Geometriye atanacak Uzamsal Referans Sistemi. |

### Dönüş Değeri

Argüman tarafından temsil edilen bir geometri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null. |
| NotSupportedException | Argüman desteklenmeyen bir tipte bir geometriyi temsil ediyor. |
| FormatException | Argüman geçerli bir Well-Known Text değil. |

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


