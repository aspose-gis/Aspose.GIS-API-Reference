---
title: "Класс GeometryOperations"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.GeometryOperations. Класс операций с геометрией предоставляет дополнительные алгоритмы геообработки для геометрий"
type: docs
weight: 2490
url: /ru/net/aspose.gis.geotools/geometryoperations/
---
## GeometryOperations class

Класс операций с геометрией предоставляет дополнительные алгоритмы геообработки для геометрий.

```csharp
public static class GeometryOperations
```

## Методы

| Имя | Описание |
| --- | --- |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline_1)(IEnumerable&lt;Point&gt;) | Построить диаграмму центральной линии для набора точек (сайтов) |
| static [BuildCenterline](../../aspose.gis.geotools/geometryoperations/buildcenterline/#buildcenterline)(Polygon) | Построить диаграмму центральной линии для полигона |
| static [CloseLinearRing](../../aspose.gis.geotools/geometryoperations/closelinearring/)(IGeometry) | Замыкает геометрические сегменты в кольцах при необходимости. |
| static [CreateMidpoints](../../aspose.gis.geotools/geometryoperations/createmidpoints/)(IGeometry) | Создать середины, добавив новую точку посередине к каждому сегменту. |
| static [DeleteNearPoints](../../aspose.gis.geotools/geometryoperations/deletenearpoints/)(IGeometry, NearPointsCleanerOptions) | Удалить точки, которые находятся слишком близко друг к другу. |
| static [ExtractGeometryCollection](../../aspose.gis.geotools/geometryoperations/extractgeometrycollection/)(VectorLayer) | Извлечь набор геометрий из слоя |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength_1)(IEnumerable&lt;Point&gt;) | Получить длину центральной линии |
| static [GetCenterlineLength](../../aspose.gis.geotools/geometryoperations/getcenterlinelength/#getcenterlinelength)(Polygon) | Получить длину центральной линии |
| static [MakeVoronoiGraph](../../aspose.gis.geotools/geometryoperations/makevoronoigraph/)(IEnumerable&lt;IPoint&gt;) | Построить диаграмму "Вороного" для набора точек (сайтов) |
| static [OrderGeometryCollection](../../aspose.gis.geotools/geometryoperations/ordergeometrycollection/)(IGeometry) | Упорядочить набор геометрий по типу в четыре коллекции (точка, линия, полигон и другие типы) |
| static [SimplifySegments](../../aspose.gis.geotools/geometryoperations/simplifysegments/)(IGeometry, SimplifySegmentsOptions) | Удалить точки, лежащие на одном сегменте. |

## Примечания

Другие алгоритмы вы можете найти в методах [`Geometry`](../../aspose.gis.geometries/geometry/)

### См. также

* namespace [Aspose.Gis.GeoTools](../../aspose.gis.geotools/)
* assembly [Aspose.GIS](../../)


