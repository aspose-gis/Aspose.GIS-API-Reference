---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IGeometry-methode. Berekent de convexe omhulling van deze geometrie"
type: docs
weight: 220
url: /nl/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Berekent de convexe omhulling van deze geometrie.

```csharp
public IGeometry GetConvexHull()
```

### Retourwaarde

Een geometrie die een convexe omhulling van deze geometrie weergeeft. Als deze geometrie geen punten heeft, is het resultaat [`Null`](../../geometry/null/). Als deze geometrie slechts één punt heeft, is het resultaat dat punt. Als deze geometrie twee punten heeft, is het resultaat een [`ILineString`](../../ilinestring/) met de punten. Als deze geometrie drie of meer punten heeft, is het resultaat een [`ILinearRing`](../../ilinearring/) die een convexe omhulling rond alle punten van de geometrie vormt.

### Zie ook

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


