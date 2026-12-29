---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Maakt een geometrie aan vanuit zijn WellKnown Binary-representatie"
type: docs
weight: 470
url: /nl/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Maakt een geometrie aan vanuit zijn Well-Known Binary-representatie.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-representatie van een geometrie. |

### Retourwaarde

Een geometrie die door het argument wordt weergegeven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |
| NotSupportedException | Argument stelt een geometrie van een niet-ondersteund type voor. |
| FormatException | Argument is geen geldige Well-Known Binary. |

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Maakt een geometrie aan vanuit zijn Well-Known Binary-representatie.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-representatie van een geometrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial Reference System dat aan de geometrie moet worden toegewezen. |

### Retourwaarde

Een geometrie die door het argument wordt weergegeven.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is null. |
| NotSupportedException | Argument stelt een geometrie van een niet-ondersteund type voor. |
| FormatException | Argument is geen geldige Well-Known Binary. |

## Opmerkingen

Als er extra bytes na de geometrie staan, wordt een FormatException-exceptie gegooid.

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


