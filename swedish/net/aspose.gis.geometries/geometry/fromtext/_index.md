---
title: "Geometry.FromText"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Skapar en geometri från dess WellKnown Text-representation"
type: docs
weight: 480
url: /sv/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Skapar en geometri från dess Well-Known Text-representation.

```csharp
public static IGeometry FromText(string wkt)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| wkt | String | Well-Known Text-representation av en geometri. |

### Returvärde

En geometri som representeras av argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |
| NotSupportedException | Argumentet representerar en geometri av en typ som inte stöds. |
| FormatException | Argumentet är inte en giltig Well-Known Text. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Skapar en geometri från dess Well-Known Text-representation.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| wkt | String | Well-Known Text-representation av en geometri. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem som ska tilldelas geometrin. |

### Returvärde

En geometri som representeras av argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |
| NotSupportedException | Argumentet representerar en geometri av en typ som inte stöds. |
| FormatException | Argumentet är inte en giltig Well-Known Text. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


