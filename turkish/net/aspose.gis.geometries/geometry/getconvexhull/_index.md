---
title: "Geometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Geometry yöntemi. Bu geometrinin konveks kılıfını (convex hull) hesaplar"
type: docs
weight: 230
url: /tr/net/aspose.gis.geometries/geometry/getconvexhull/
---
## Geometry.GetConvexHull method

Bu geometrinin konveks kılıfını hesaplar.

```csharp
public IGeometry GetConvexHull()
```

### Dönüş Değeri

Bu geometrinin konveks kılıfını temsil eden bir geometri. Eğer bu geometrinin hiç noktası yoksa sonuç [`Null`](../null/) olur. Eğer sadece bir noktası varsa sonuç o noktadır. Eğer sadece iki noktası varsa sonuç bu noktalarla bir [`ILineString`](../../ilinestring/) olur. Eğer üç veya daha fazla noktası varsa sonuç, tüm geometri noktalarının etrafında bir konveks kılıf temsil eden bir [`ILinearRing`](../../ilinearring/) olur.

### Ayrıca Bakınız

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


