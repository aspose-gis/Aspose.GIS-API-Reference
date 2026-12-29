---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Calcola l'involucro convesso di questa geometria"
type: docs
weight: 230
url: /it/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Calcola l'involucro convesso di questa geometria.

```csharp
public IGeometry GetConvexHull()
```

### Valore di ritorno

Una geometria che rappresenta l'involucro convesso di questa geometria. Se questa geometria non ha punti, il risultato è [`Null`](../null/). Se ha un solo punto, il risultato è quel punto. Se ha due punti, il risultato è [`ILineString`](../../ilinestring/) con i punti. Se ha tre o più punti, il risultato è [`ILinearRing`](../../ilinearring/) che rappresenta un involucro convesso attorno a tutti i punti delle geometrie.

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


