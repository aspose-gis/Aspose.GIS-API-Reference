---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Skapar en geometri från dess WellKnown Binary-representation"
type: docs
weight: 470
url: /sv/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Skapar en geometri från dess Well-Known Binary-representation.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-representation av en geometri. |

### Returvärde

En geometri som representeras av argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |
| NotSupportedException | Argumentet representerar en geometri av en typ som inte stöds. |
| FormatException | Argumentet är inte en giltig Well-Known Binary. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Skapar en geometri från dess Well-Known Binary-representation.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-representation av en geometri. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatialt referenssystem som ska tilldelas geometrin. |

### Returvärde

En geometri som representeras av argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är null. |
| NotSupportedException | Argumentet representerar en geometri av en typ som inte stöds. |
| FormatException | Argumentet är inte en giltig Well-Known Binary. |

## Anmärkningar

Om det finns extra byte efter geometrin kastas ett FormatException-undantag.

### Se även

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


