---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie."
type: docs
weight: 230
url: /de/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| andere | IGeometry | Eine Geometrie, zu der die Entfernung gefunden werden soll. |

### Rückgabewert

Wenn beide Geometrien nicht [`IsEmpty`](../isempty/) sind – die Entfernung zwischen den nächstgelegenen Punkten der Geometrien. Wenn mindestens eine Geometrie leer ist, wird -1 zurückgegeben.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


