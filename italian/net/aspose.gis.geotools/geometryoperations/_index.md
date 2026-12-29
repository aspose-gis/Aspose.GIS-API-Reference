---
title: "Classe GeometryOperations"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.GeoTools.GeometryOperations. La classe di operazioni geometriche fornisce algoritmi di geoprocessamento aggiuntivi per le geometrie"
type: docs
weight: 2490
url: /it/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

La classe di operazioni geometriche fornisce algoritmi di geoprocessing aggiuntivi per le geometrie.

```csharp
public static class GeometryOperations
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Crea diagramma della linea centrale per una collezione di punti (siti) |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Crea diagramma della linea centrale per poligono |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Chiude i segmenti geometrici negli anelli se necessario. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Crea punti medi aggiungendo un nuovo punto al centro di ciascun segmento. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Elimina i punti che sono troppo vicini tra loro. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Estrai la collezione di geometrie dal livello |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Ottieni la lunghezza della linea centrale |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Ottieni la lunghezza della linea centrale |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Crea diagramma "Voronoi" per una collezione di punti (siti) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Ordina la collezione di geometrie per tipo in quattro collezioni (punto, linea, poligono e altri tipi) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Elimina i punti che giacciono sullo stesso segmento. |

## Osservazioni

Altri algoritmi che puoi trovare nei metodi di [`Geometry`](../../aspose.gis.geometries/geometry/)

### Vedi anche

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


