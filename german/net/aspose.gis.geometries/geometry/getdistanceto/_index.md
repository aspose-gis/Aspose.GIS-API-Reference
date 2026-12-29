---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry-Methode. Berechnet den minimalen Abstand zwischen dieser Geometrie und einer angegebenen Geometrie."
type: docs
weight: 240
url: /de/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) der Geometrien sind nicht äquivalent. Sie können [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) verwenden, um die Geometrien in dasselbe räumliche Referenzsystem zu konvertieren. |

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


