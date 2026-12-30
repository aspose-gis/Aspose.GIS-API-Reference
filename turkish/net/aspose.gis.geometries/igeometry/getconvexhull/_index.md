---
title: "IGeometry.GetConvexHull"
second_title: "Aspose.GIS for .NET API Referansı"
description: "IGeometry yöntemi. Bu geometrinin konveks kılıfını hesaplar"
type: docs
weight: 220
url: /tr/net/aspose.gis.geometries/igeometry/getconvexhull/
---
## IGeometry.GetConvexHull method

Bu geometrinin konveks kılıfını hesaplar.

```csharp
public IGeometry GetConvexHull()
```

### Dönüş Değeri

Bu geometrinin konveks kılıfını temsil eden bir geometri. Bu geometrinin hiç noktası yoksa sonuç [`Null`](../../geometry/null/) olur. Sadece bir noktası varsa sonuç bu nokta olur. İki noktası varsa sonuç noktalarla birlikte [`ILineString`](../../ilinestring/) olur. Üç veya daha fazla noktası varsa sonuç, tüm geometri noktalarının etrafında bir konveks kılıf temsil eden [`ILinearRing`](../../ilinearring/) olur.

### Ayrıca Bakınız

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


