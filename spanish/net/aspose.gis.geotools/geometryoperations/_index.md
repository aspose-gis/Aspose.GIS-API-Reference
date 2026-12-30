---
title: "Clase GeometryOperations"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.GeometryOperations. La clase de operaciones geométricas proporciona algoritmos de geoprocesamiento adicionales para geometrías"
type: docs
weight: 2490
url: /es/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

La clase de operaciones de geometría proporciona algoritmos de geoprocesamiento adicionales para geometrías.

```csharp
public static class GeometryOperations
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Construir diagrama de línea central para una colección de puntos (sitios) |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Construir diagrama de línea central para polígono |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Cierra segmentos geométricos en anillos si es necesario. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Crear puntos medios añadiendo un nuevo punto en el centro de cada segmento. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Eliminar puntos que están demasiado cerca unos de otros. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Extraer colección de geometrías de la capa |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Obtener longitud de la línea central |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Obtener longitud de la línea central |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Construir diagrama "Voronoi" para una colección de puntos (sitios) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Ordenar la colección de geometrías por tipo en cuatro colecciones (punto, línea, polígono y otro tipo) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Eliminar puntos que se encuentran en el mismo segmento. |

## Observaciones

Otros algoritmos que puedes encontrar en los métodos de [`Geometry`](../../aspose.gis.geometries/geometry/)

### Ver también

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


