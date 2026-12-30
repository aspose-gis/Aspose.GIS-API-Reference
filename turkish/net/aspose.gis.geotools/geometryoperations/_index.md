---
title: "GeometryOperations sınıfı"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.GeoTools.GeometryOperations sınıfı. Geometri işlemleri sınıfı, geometriler için ek jeoprocessing algoritmaları sağlar."
type: docs
weight: 2490
url: /tr/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

Geometri işlemleri sınıfı, geometriler için ek coğrafi işlem algoritmaları sağlar.

```csharp
public static class GeometryOperations
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Nokta (site) koleksiyonu için merkez hat diyagramı oluştur |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Poligon için merkez hat diyagramı oluştur |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Gerektiğinde halkalardaki geometrik segmentleri kapatır. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Her segmente ortada yeni bir nokta ekleyerek orta noktalar oluştur. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Birbirine çok yakın olan noktaları sil. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Katmandan geometri koleksiyonunu çıkar |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Merkez hat uzunluğunu al |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Merkez hat uzunluğunu al |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Nokta (site) koleksiyonu için "Voronoi" diyagramı oluştur |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Geometri koleksiyonunu türüne göre dört koleksiyona (nokta, çizgi, poligon ve diğer tür) sırala |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Aynı segmentte bulunan noktaları sil. |

## Açıklamalar

Diğer algoritmaları [`Geometry`](../../aspose.gis.geometries/geometry/) metodlarında bulabilirsiniz

### Ayrıca Bakınız

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


