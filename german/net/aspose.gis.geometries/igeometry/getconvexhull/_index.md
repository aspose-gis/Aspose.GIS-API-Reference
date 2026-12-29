---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IGeometry-Methode. Berechnet die konvexe Hülle dieser Geometrie"
type: docs
weight: 220
url: /de/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Berechnet die konvexe Hülle dieser Geometrie.

```csharp
public IGeometry GetConvexHull()
```

### Rückgabewert

Eine Geometrie, die die konvexe Hülle dieser Geometrie darstellt. Hat diese Geometrie keine Punkte, ist das Ergebnis [`Null`](../../geometry/null/). Hat sie nur einen Punkt, ist das Ergebnis dieser Punkt. Hat sie nur zwei Punkte, ist das Ergebnis ein [`ILineString`](../../ilinestring/) mit den Punkten. Hat sie drei oder mehr Punkte, ist das Ergebnis ein [`ILinearRing`](../../ilinearring/), das eine konvexe Hülle um alle Punkte der Geometrie darstellt.

### Siehe auch

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


