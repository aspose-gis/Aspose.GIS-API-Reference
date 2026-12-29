---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie"
type: docs
weight: 260
url: /de/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

Erstellt eine Schnittmenge zwischen dieser Geometrie und einer angegebenen Geometrie.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie, mit der die Schnittmenge berechnet werden soll. |

### Rückgabewert

Eine Geometrie, die die Schnittmenge dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält die Punktmenge, die sowohl in dieser Geometrie als auch im Argument vorkommt.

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


