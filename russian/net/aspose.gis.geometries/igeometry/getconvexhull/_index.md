---
title: "IGeometry.GetConvexHull"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Вычисляет выпуклую оболочку этой геометрии"
type: docs
weight: 220
url: /ru/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Вычисляет выпуклую оболочку этой геометрии.

```csharp
public IGeometry GetConvexHull()
```

### Возвращаемое значение

Геометрия, представляющая выпуклую оболочку этой геометрии. Если у этой геометрии нет точек, результатом будет [`Null`](../../geometry/null/). Если у этой геометрии только одна точка, результатом будет эта точка. Если у этой геометрии только две точки, результатом будет [`ILineString`](../../ilinestring/) с этими точками. Если у этой геометрии три и более точек, результатом будет [`ILinearRing`](../../ilinearring/), представляющий выпуклую оболочку вокруг всех точек геометрии.

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


