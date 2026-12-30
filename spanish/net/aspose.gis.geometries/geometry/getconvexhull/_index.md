---
title: "Geometry.GetConvexHull"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Calcula la envolvente convexa de esta geometría"
type: docs
weight: 230
url: /es/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Calcula la envolvente convexa de esta geometría.

```csharp
public IGeometry GetConvexHull()
```

### Valor devuelto

Una geometría que representa una envolvente convexa de esta geometría. Si esta geometría no tiene puntos, el resultado es [`Null`](../null/). Si esta geometría tiene solo un punto, el resultado es ese punto. Si esta geometría tiene solo dos puntos, el resultado es [`ILineString`](../../ilinestring/) con los puntos. Si esta geometría tiene tres o más puntos, el resultado es [`ILinearRing`](../../ilinearring/) que representa una envolvente convexa alrededor de todos los puntos de las geometrías.

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


