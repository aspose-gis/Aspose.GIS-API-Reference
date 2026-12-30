---
title: "Klass GeometryOperations"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.GeoTools.GeometryOperations-klass. Geometrioperationsklassen tillhandahåller ytterligare geoprocesseringsalgoritmer för geometrier"
type: docs
weight: 2490
url: /sv/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

Geometrioperationsklassen tillhandahåller ytterligare geoprocesseringsalgoritmer för geometrier.

```csharp
public static class GeometryOperations
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Bygg centrumlinjediagram för en samling punkter (platser) |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Bygg centrumlinjediagram för polygon |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Stänger geometriska segment i ringar om det behövs. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Skapa mittpunkter genom att lägga till en ny punkt i mitten av varje segment. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Ta bort punkter som ligger för nära varandra. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Extrahera geometrisamling från lager |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Hämta centrumlinjelängd |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Hämta centrumlinjelängd |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Bygg "Voronoi"-diagram för en samling punkter (platser) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Ordna geometrisamling efter typ till fyra samlingar (punkt, linje, polygon och annan typ) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Ta bort punkter som ligger på samma segment. |

## Anmärkningar

Andra algoritmer kan du hitta i metoderna för [`Geometry`](../../aspose.gis.geometries/geometry/)

### Se även

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


