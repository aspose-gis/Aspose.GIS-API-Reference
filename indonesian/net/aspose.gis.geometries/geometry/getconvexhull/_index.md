---
title: "Geometry.GetConvexHull"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menghitung convex hull dari geometri ini"
type: docs
weight: 230
url: /id/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Menghitung convex hull geometri ini.

```csharp
public IGeometry GetConvexHull()
```

### Nilai Kembali

Geometri yang mewakili convex hull dari geometri ini. Jika geometri ini tidak memiliki titik maka hasilnya adalah [`Null`](../null/). Jika geometri ini hanya memiliki satu titik maka hasilnya adalah titik tersebut. Jika geometri ini hanya memiliki dua titik maka hasilnya adalah [`ILineString`](../../ilinestring/) dengan titik-titik tersebut. Jika geometri ini memiliki tiga titik atau lebih maka hasilnya adalah [`ILinearRing`](../../ilinearring/) yang mewakili convex hull di sekitar semua titik geometri.

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


