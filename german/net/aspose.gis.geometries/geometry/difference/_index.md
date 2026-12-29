---
title: "Geometry.Difference"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Subtrahiert eine angegebene Geometrie von dieser Geometrie"
type: docs
weight: 180
url: /de/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Subtrahiert eine angegebene Geometrie von dieser Geometrie.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine zu subtrahierende Geometrie. |

### Rückgabewert

Eine Geometrie, die die Differenz dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält einen Punktesatz, der in dieser Geometrie vorhanden ist, aber nicht in einem Argument.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | *other* ist `null`. |
| ArgumentException | Eine der Geometrien ist in einer Weise ungültig, dass der Vorgang nicht abgeschlossen werden kann. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


