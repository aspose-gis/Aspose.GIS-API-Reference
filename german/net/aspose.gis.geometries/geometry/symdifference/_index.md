---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie."
type: docs
weight: 380
url: /de/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Erstellt die symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie, mit der die symmetrische Differenz berechnet werden soll. |

### Rückgabewert

Eine Geometrie, die die symmetrische Differenz dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält die Punktmenge, die in einer der Geometrien, aber nicht in beiden vorhanden ist.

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


