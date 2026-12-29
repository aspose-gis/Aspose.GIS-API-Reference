---
title: "IGeometry.Union"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry Methode. Vereinigt diese Geometrie mit einer angegebenen Geometrie"
type: docs
weight: 370
url: /de/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

Vereint diese Geometrie mit einer angegebenen Geometrie.

```csharp
public IGeometry Union(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie, mit der vereinigt werden soll. |

### Rückgabewert

Eine Geometrie, die die Vereinigung dieser Geometrie und eines Arguments darstellt. Die Ergebnisgeometrie enthält die Punktmenge, die in dieser Geometrie oder im Argument vorhanden ist.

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


