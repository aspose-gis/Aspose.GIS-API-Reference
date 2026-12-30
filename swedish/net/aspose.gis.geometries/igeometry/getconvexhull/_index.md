---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry metod. Beräknar konvex hölje för denna geometri"
type: docs
weight: 220
url: /sv/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Beräknar konvexa höljet för denna geometri.

```csharp
public IGeometry GetConvexHull()
```

### Returvärde

En geometri som representerar ett konvext hölje för denna geometri. Om denna geometri saknar punkter är resultatet [`Null`](../../geometry/null/). Om den har endast en punkt är resultatet den punkten. Om den har två punkter är resultatet [`ILineString`](../../ilinestring/) med punkterna. Om den har tre eller fler punkter är resultatet [`ILinearRing`](../../ilinearring/) som representerar ett konvext hölje runt alla geometrins punkter.

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


