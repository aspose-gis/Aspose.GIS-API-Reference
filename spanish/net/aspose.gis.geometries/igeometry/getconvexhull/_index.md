---
title: "IGeometry.GetConvexHull"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "IGeometry método. Calcula la envolvente convexa de esta geometría"
type: docs
weight: 220
url: /es/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Calcula la envolvente convexa de esta geometría.

```csharp
public IGeometry GetConvexHull()
```

### Valor devuelto

Una geometría que representa una envolvente convexa de esta geometría. Si esta geometría no tiene puntos, el resultado es [`Null`](../../geometry/null/). Si esta geometría tiene solo un punto, el resultado es ese punto. Si esta geometría tiene solo dos puntos, el resultado es [`ILineString`](../../ilinestring/) con los puntos. Si esta geometría tiene tres o más puntos, el resultado es [`ILinearRing`](../../ilinearring/) que representa una envolvente convexa alrededor de todos los puntos de la geometría.

### Ver también

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


