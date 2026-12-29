---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "IGeometry method. Calcola l'involucro convesso di questa geometria"
type: docs
weight: 220
url: /it/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Calcola l'involucro convesso di questa geometria.

```csharp
public IGeometry GetConvexHull()
```

### Valore di ritorno

Una geometria che rappresenta l'involucro convesso di questa geometria. Se questa geometria non ha punti, il risultato è [`Null`](../../geometry/null/). Se ha un solo punto, il risultato è quel punto. Se ha due punti, il risultato è [`ILineString`](../../ilinestring/) con i punti. Se ha tre o più punti, il risultato è [`ILinearRing`](../../ilinearring/) che rappresenta un involucro convesso attorno a tutti i punti delle geometrie.

### Vedi anche

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


