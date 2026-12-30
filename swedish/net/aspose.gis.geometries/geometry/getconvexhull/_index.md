---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Beräknar konvexa höljet för denna geometri"
type: docs
weight: 230
url: /sv/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Beräknar konvexa höljet för denna geometri.

```csharp
public IGeometry GetConvexHull()
```

### Returvärde

En geometri som representerar ett konvext hölje för denna geometri. Om denna geometri saknar punkter blir resultatet [`Null`](../null/). Om den har endast en punkt blir resultatet den punkten. Om den har två punkter blir resultatet [`ILineString`](../../ilinestring/) med punkterna. Om den har tre eller fler punkter blir resultatet [`ILinearRing`](../../ilinearring/) som representerar ett konvext hölje kring alla geometrins punkter.

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


