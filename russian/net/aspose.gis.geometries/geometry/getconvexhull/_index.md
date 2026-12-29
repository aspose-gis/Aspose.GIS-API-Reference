---
title: "Geometry.GetConvexHull"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Вычисляет выпуклую оболочку этой геометрии"
type: docs
weight: 230
url: /ru/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Вычисляет выпуклую оболочку этой геометрии.

```csharp
public IGeometry GetConvexHull()
```

### Возвращаемое значение

Геометрия, представляющая выпуклую оболочку этой геометрии. Если у этой геометрии нет точек, результат — [`Null`](../null/). Если у этой геометрии только одна точка, результат — эта точка. Если у этой геометрии только две точки, результат — [`ILineString`](../../ilinestring/) с этими точками. Если у этой геометрии три и более точек, результат — [`ILinearRing`](../../ilinearring/), представляющий выпуклую оболочку вокруг всех точек геометрий.

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


