---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Geometry‑Methode. Berechnet die konvexe Hülle dieser Geometrie"
type: docs
weight: 230
url: /de/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Berechnet die konvexe Hülle dieser Geometrie.

```csharp
public IGeometry GetConvexHull()
```

### Rückgabewert

Eine Geometrie, die die konvexe Hülle dieser Geometrie darstellt. Wenn diese Geometrie keine Punkte hat, ist das Ergebnis [`Null`](../null/). Wenn sie nur einen Punkt hat, ist das Ergebnis dieser Punkt. Wenn sie nur zwei Punkte hat, ist das Ergebnis [`ILineString`](../../ilinestring/) mit den Punkten. Hat sie drei oder mehr Punkte, ist das Ergebnis [`ILinearRing`](../../ilinearring/), das eine konvexe Hülle um alle Punkte der Geometrien darstellt.

### Siehe auch

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


