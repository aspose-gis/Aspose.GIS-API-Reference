---
title: "Geometry.FromBinary"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Erstellt eine Geometrie aus ihrer WellKnown Binary-Darstellung"
type: docs
weight: 470
url: /de/net/aspose.gis.geometries/geometry/frombinary/
---
## FromBinary(byte[]) {#frombinary}

Erstellt eine Geometrie aus ihrer Well-Known-Binary-Darstellung.

```csharp
public static IGeometry FromBinary(byte[] wkb)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-Darstellung einer Geometrie. |

### Rückgabewert

Eine Geometrie, die durch das Argument dargestellt wird.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |
| NotSupportedException | Argument stellt eine Geometrie eines nicht unterstützten Typs dar. |
| FormatException | Argument ist kein gültiges Well-Known Binary. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromBinary(byte[], SpatialReferenceSystem) {#frombinary_1}

Erstellt eine Geometrie aus ihrer Well-Known-Binary-Darstellung.

```csharp
public static IGeometry FromBinary(byte[] wkb, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| wkb | Byte[] | Well-Known Binary-Darstellung einer Geometrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial Reference System, das der Geometrie zugewiesen werden soll. |

### Rückgabewert

Eine Geometrie, die durch das Argument dargestellt wird.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |
| NotSupportedException | Argument stellt eine Geometrie eines nicht unterstützten Typs dar. |
| FormatException | Argument ist kein gültiges Well-Known Binary. |

## Bemerkungen

Wenn nach der Geometrie zusätzliche Bytes vorhanden sind, wird eine FormatException-Ausnahme ausgelöst.

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


