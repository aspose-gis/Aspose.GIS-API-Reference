---
title: "IGeometry.GetConvexHull"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menghitung convex hull dari geometri ini"
type: docs
weight: 220
url: /id/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Menghitung convex hull geometri ini.

```csharp
public IGeometry GetConvexHull()
```

### Nilai Kembali

Geometri yang merepresentasikan convex hull dari geometri ini. Jika geometri ini tidak memiliki titik maka hasilnya adalah [`Null`](../../geometry/null/). Jika geometri ini hanya memiliki satu titik maka hasilnya adalah titik tersebut. Jika geometri ini hanya memiliki dua titik maka hasilnya adalah [`ILineString`](../../ilinestring/) dengan titik-titik tersebut. Jika geometri ini memiliki tiga atau lebih titik maka hasilnya adalah [`ILinearRing`](../../ilinearring/) yang merepresentasikan convex hull di sekitar semua titik geometri.

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


