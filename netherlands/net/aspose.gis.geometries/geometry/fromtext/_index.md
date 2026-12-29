---
title: "Geometry.FromText"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Creëert een geometrie vanuit zijn WellKnown Text-representatie."
type: docs
weight: 480
url: /nl/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Maakt een geometrie aan vanuit zijn Well-Known Text-representatie.

```csharp
public static IGeometry FromText(string wkt)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wkt | String | Well-Known Text-representatie van een geometrie. |

### Retourwaarde

Een geometrie die door het argument wordt weergegeven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |
| NotSupportedException | Argument stelt een geometrie van een niet-ondersteund type voor. |
| FormatException | Argument is geen geldige Well-Known Text. |

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Maakt een geometrie aan vanuit zijn Well-Known Text-representatie.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wkt | String | Well-Known Text-representatie van een geometrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial Reference System dat aan de geometrie moet worden toegewezen. |

### Retourwaarde

Een geometrie die door het argument wordt weergegeven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |
| NotSupportedException | Argument stelt een geometrie van een niet-ondersteund type voor. |
| FormatException | Argument is geen geldige Well-Known Text. |

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


