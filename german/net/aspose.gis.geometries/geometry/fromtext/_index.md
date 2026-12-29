---
title: "Geometry.FromText"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Erstellt eine Geometrie aus ihrer WellKnown-Text-Darstellung."
type: docs
weight: 480
url: /de/net/aspose.gis.geometries/geometry/fromtext/
---
## FromText(string) {#fromtext}

Erstellt eine Geometrie aus ihrer Well-Known-Text-Darstellung.

```csharp
public static IGeometry FromText(string wkt)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| wkt | String | Well-Known-Text-Darstellung einer Geometrie. |

### Rückgabewert

Eine Geometrie, die durch das Argument dargestellt wird.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |
| NotSupportedException | Argument stellt eine Geometrie eines nicht unterstützten Typs dar. |
| FormatException | Argument ist kein gültiger Well-Known Text. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## FromText(string, SpatialReferenceSystem) {#fromtext_1}

Erstellt eine Geometrie aus ihrer Well-Known-Text-Darstellung.

```csharp
public static IGeometry FromText(string wkt, SpatialReferenceSystem spatialReferenceSystem)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| wkt | String | Well-Known-Text-Darstellung einer Geometrie. |
| spatialReferenceSystem | SpatialReferenceSystem | Spatial Reference System, das der Geometrie zugewiesen werden soll. |

### Rückgabewert

Eine Geometrie, die durch das Argument dargestellt wird.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist null. |
| NotSupportedException | Argument stellt eine Geometrie eines nicht unterstützten Typs dar. |
| FormatException | Argument ist kein gültiger Well-Known Text. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


