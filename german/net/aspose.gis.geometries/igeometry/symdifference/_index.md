---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry Methode. Erstellt eine symmetrische Differenz zwischen dieser Geometrie und einer angegebenen Geometrie"
type: docs
weight: 330
url: /de/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


