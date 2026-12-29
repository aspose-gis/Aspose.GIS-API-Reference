---
title: "Класс Polygon"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Geometries.Polygon. Полигон — это плоская поверхность, определяемая 1 внешней границей и 0 или более внутренними границами"
type: docs
weight: 2980
url: /ru/net/aspose.gis.geometries/polygon/
---
## Polygon class

`Polygon` — это плоская поверхность, определяемая 1 внешней границей и 0 или более внутренними границами.

```csharp
public class Polygon : Surface, IPolygon
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Polygon](polygon/#constructor)() | Инициализирует новый экземпляр класса `Polygon`. |
| [Polygon](polygon/#constructor_1)(ILinearRing) | Инициализирует новый экземпляр класса `Polygon`. |
| [Polygon](polygon/#constructor_2)(ILinearRing, IEnumerable&lt;ILinearRing&gt;) | Инициализирует новый экземпляр класса `Polygon`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Возвращает количество координатных измерений для этой [`Geometry`](../geometry/). |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Возвращает топологическое измерение этой [`Geometry`](../geometry/). |
| [ExteriorRing](../../aspose.gis.geometries/polygon/exteriorring/) { get; set; } | Возвращает внешнее кольцо. |
| override [GeometryType](../../aspose.gis.geometries/polygon/geometrytype/) { get; } | Получает тип геометрии. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Получает значение, указывающее, является ли эта геометрия или содержит кривую (не линейную) геометрию. |
| override [HasM](../../aspose.gis.geometries/polygon/hasm/) { get; set; } | Получает значение, указывающее, имеет ли этот экземпляр координату M. |
| override [HasZ](../../aspose.gis.geometries/polygon/hasz/) { get; set; } | Получает значение, указывающее, имеет ли этот экземпляр координату Z. |
| [InteriorRingsCount](../../aspose.gis.geometries/polygon/interiorringscount/) { get; } | Возвращает количество внутренних колец. |
| override [IsEmpty](../../aspose.gis.geometries/polygon/isempty/) { get; } | Получает значение, указывающее, пуст ли этот экземпляр. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Получает значение, указывающее, является ли этот экземпляр простым с точки зрения SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Получает значение, указывающее, является ли этот экземпляр действительным. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/polygon/spatialreferencesystem/) { get; set; } | Получает SpatialReferenceSystem этого экземпляра. Это свойство может быть `null`, если SpatialReferenceSystem неизвестна. Присвоение нового SpatialReferenceSystem не выполнит преобразование координат, изменится только ссылка. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/polygon/addinteriorring/)(ILinearRing) | Добавляет внутреннее кольцо. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Преобразует эту геометрию в её представление Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/polygon/clone/)() | Создаёт клон этого экземпляра. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Определяет, покрывается ли эта геометрия указанной геометрией. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Определяет, покрывает ли эта геометрия указанную геометрию. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Вычитает указанную геометрию из этой геометрии. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Определяет, не пересекается ли эта геометрия с указанной геометрией. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals)(ICurvePolygon) | Определяет, равен ли указанный объект текущему объекту. |
| [Equals](../../aspose.gis.geometries/polygon/equals/#equals_1)(IPolygon) | Определяет, равен ли указанный объект текущему объекту. |
| override [Equals](../../aspose.gis.geometries/polygon/equals/#equals_2)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Вычисляет площадь этой геометрии. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Вычисляет буферную область вокруг этой геометрии. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Вычисляет центр тяжести этой геометрии. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Вычисляет выпуклую оболочку этой геометрии. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Вычисляет минимальное расстояние между этой геометрией и указанной геометрией. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Вычисляет и возвращает ограничивающий охват этой геометрии. |
| override [GetHashCode](../../aspose.gis.geometries/polygon/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [GetInteriorRing](../../aspose.gis.geometries/polygon/getinteriorring/)(int) | Возвращает внутреннее кольцо по его индексу. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Вычисляет длину этой геометрии. |
| override [GetPointOnSurface](../../aspose.gis.geometries/polygon/getpointonsurface/)() | Находит точку, которая гарантированно находится на этом полигоне. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Создает пересечение между этой геометрией и указанной геометрией. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Определяет, пересекает ли эта геометрия указанную область. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Определяет, перекрывается ли эта геометрия с указанной геометрией. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Определяет, соответствует ли матрица пересечения DE-9IM этой геометрии и указанной геометрии предоставленному шаблону. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Получает полигоны, представленные в виде линий этой геометрии. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Округляет координату M до указанного количества знаков после запятой. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Округляет координаты X и Y до указанного количества знаков после запятой. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Округляет координату Z до указанного количества знаков после запятой. |
| override [SetEmpty](../../aspose.gis.geometries/polygon/setempty/)() | Делает эту [`Geometry`](../geometry/) пустой. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Определяет, содержит ли эта геометрия пространственно указанную геометрию. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Определяет, равна ли эта геометрия пространственно указанной геометрии. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Создает симметричную разность между этой геометрией и указанной геометрией. |
| [ToEditable](../../aspose.gis.geometries/polygon/toeditable/#toeditable_1)() | Получает редактируемую копию этой геометрии. (3 метода) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Получает редактируемую копию этой геометрии. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Получает приближённую или эквивалентную безкривую версию этой геометрии, используя значение `tolerance` по умолчанию. (2 метода) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Получает приближённую или эквивалентную безкривую версию этой геометрии, используя указанный `tolerance`. (2 метода) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Преобразует эту геометрию в представление Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Определяет, соприкасаются ли эта геометрия и указанная геометрия. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Объединяет эту геометрию и указанную геометрию. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Определяет, находится ли эта геометрия внутри указанной области. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Определяет, находится ли эта геометрия внутри указанной геометрии. |
| [operator ==](../../aspose.gis.geometries/polygon/op_equality/) | Реализует оператор ==. |
| [operator !=](../../aspose.gis.geometries/polygon/op_inequality/) | Реализует оператор !=. |

### См. также

* class [Surface](../surface/)
* interface [IPolygon](../ipolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


