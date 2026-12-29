---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Geometry-methode. Berekent de convexe omhulling van deze geometrie"
type: docs
weight: 230
url: /nl/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Berekent de convexe omhulling van deze geometrie.

```csharp
public IGeometry GetConvexHull()
```

### Retourwaarde

Een geometrie die een convexe omhulling van deze geometrie vertegenwoordigt. Als deze geometrie geen punten heeft, is het resultaat [`Null`](../null/). Als deze geometrie slechts één punt heeft, is het resultaat dat punt. Als deze geometrie slechts twee punten heeft, is het resultaat een [`ILineString`](../../ilinestring/) met die punten. Als deze geometrie drie of meer punten heeft, is het resultaat een [`ILinearRing`](../../ilinearring/) die een convexe omhulling rond alle punten van de geometrieën vertegenwoordigt.

### Zie ook

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


