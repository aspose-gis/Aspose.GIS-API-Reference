---
title: "Класс CurvePolygon"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Geometries.CurvePolygon. Плоская поверхность, определённая 1 внешней границей и 0 или более внутренними границами"
type: docs
weight: 2690
url: /ru/net/aspose.gis.geometries/curvepolygon/
---
## CurvePolygon class

Плоская поверхность, определяемая 1 внешней границей и 0 или более внутренними границами.

```csharp
public class CurvePolygon : Surface, ICurvePolygon
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [CurvePolygon](curvepolygon/#constructor)() | Инициализирует новый экземпляр класса `CurvePolygon`. |
| [CurvePolygon](curvepolygon/#constructor_1)(ICurve) | Инициализирует новый экземпляр класса `CurvePolygon`. |
| [CurvePolygon](curvepolygon/#constructor_2)(ICurve, IEnumerable&lt;ICurve&gt;) | Инициализирует новый экземпляр класса `CurvePolygon`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Возвращает количество координатных измерений для этой [`Geometry`](../geometry/). |
| [Dimension](../../aspose.gis.geometries/surface/dimension/) { get; } | Возвращает топологическое измерение этой [`Geometry`](../geometry/). |
| [ExteriorRing](../../aspose.gis.geometries/curvepolygon/exteriorring/) { get; set; } | Возвращает внешнее кольцо. |
| override [GeometryType](../../aspose.gis.geometries/curvepolygon/geometrytype/) { get; } | Получает тип геометрии. |
| override [HasCurveGeometry](../../aspose.gis.geometries/curvepolygon/hascurvegeometry/) { get; } | Получает значение, указывающее, является ли эта геометрия или содержит кривую (не линейную) геометрию. |
| [HasM](../../aspose.gis.geometries/curvepolygon/hasm/) { get; set; } | Получает значение, указывающее, имеет ли этот экземпляр координату M. |
| [HasZ](../../aspose.gis.geometries/curvepolygon/hasz/) { get; set; } | Получает значение, указывающее, имеет ли этот экземпляр координату Z. |
| [InteriorRingsCount](../../aspose.gis.geometries/curvepolygon/interiorringscount/) { get; } | Возвращает количество внутренних колец. |
| override [IsEmpty](../../aspose.gis.geometries/curvepolygon/isempty/) { get; } | Получает значение, указывающее, пуст ли этот экземпляр. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Получает значение, указывающее, является ли этот экземпляр простым с точки зрения SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Получает значение, указывающее, является ли этот экземпляр действительным. |
| [SpatialReferenceSystem](../../aspose.gis.geometries/curvepolygon/spatialreferencesystem/) { get; set; } | Получает SpatialReferenceSystem этого экземпляра. Это свойство может быть `null`, если SpatialReferenceSystem неизвестна. Присвоение нового SpatialReferenceSystem не выполнит преобразование координат, изменится только ссылка. |

## Методы

| Имя | Описание |
| --- | --- |
| [AddInteriorRing](../../aspose.gis.geometries/curvepolygon/addinteriorring/)(ICurve) | Добавляет внутреннее кольцо. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Преобразует эту геометрию в её представление Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/curvepolygon/clone/)() | Создаёт клон этого экземпляра. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Определяет, покрывается ли эта геометрия указанной геометрией. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Определяет, покрывает ли эта геометрия указанную геометрию. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Вычитает указанную геометрию из этой геометрии. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Определяет, не пересекается ли эта геометрия с указанной геометрией. |
| [Equals](../../aspose.gis.geometries/curvepolygon/equals/#equals)(ICurvePolygon) | Указывает, равен ли текущий объект другому объекту того же типа. |
| override [Equals](../../aspose.gis.geometries/curvepolygon/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Вычисляет площадь этой геометрии. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Вычисляет буферную область вокруг этой геометрии. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Вычисляет центр тяжести этой геометрии. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Вычисляет выпуклую оболочку этой геометрии. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Вычисляет минимальное расстояние между этой геометрией и указанной геометрией. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Вычисляет и возвращает ограничивающий охват этой геометрии. |
| override [GetHashCode](../../aspose.gis.geometries/curvepolygon/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [GetInteriorRing](../../aspose.gis.geometries/curvepolygon/getinteriorring/)(int) | Возвращает внутреннее кольцо по его индексу. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Вычисляет длину этой геометрии. |
| override [GetPointOnSurface](../../aspose.gis.geometries/curvepolygon/getpointonsurface/)() | Находит точку, которая гарантированно находится на этом изогнутом полигоне. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Создает пересечение между этой геометрией и указанной геометрией. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Определяет, пересекает ли эта геометрия указанную область. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Определяет, перекрывается ли эта геометрия с указанной геометрией. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Определяет, соответствует ли матрица пересечения DE-9IM этой геометрии и указанной геометрии предоставленному шаблону. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Получает полигоны, представленные в виде линий этой геометрии. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Округляет координату M до указанного количества знаков после запятой. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Округляет координаты X и Y до указанного количества знаков после запятой. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Округляет координату Z до указанного количества знаков после запятой. |
| override [SetEmpty](../../aspose.gis.geometries/curvepolygon/setempty/)() | Делает эту [`Geometry`](../geometry/) пустой. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Определяет, содержит ли эта геометрия пространственно указанную геометрию. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Определяет, равна ли эта геометрия пространственно указанной геометрии. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Создает симметричную разность между этой геометрией и указанной геометрией. |
| [ToEditable](../../aspose.gis.geometries/curvepolygon/toeditable/#toeditable)() | Получает редактируемую копию этой геометрии. (3 метода) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Получает редактируемую копию этой геометрии. |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)() | Получает приближённую или эквивалентную безкривую версию этой геометрии, используя значение `tolerance` по умолчанию. (2 метода) |
| [ToLinearGeometry](../../aspose.gis.geometries/surface/tolineargeometry/)(double) | Получает приближённую или эквивалентную безкривую версию этой геометрии, используя указанный `tolerance`. (2 метода) |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Преобразует эту геометрию в представление Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Определяет, соприкасаются ли эта геометрия и указанная геометрия. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Объединяет эту геометрию и указанную геометрию. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Определяет, находится ли эта геометрия внутри указанной области. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Определяет, находится ли эта геометрия внутри указанной геометрии. |
| [operator ==](../../aspose.gis.geometries/curvepolygon/op_equality/) | Реализует оператор ==. |
| [operator !=](../../aspose.gis.geometries/curvepolygon/op_inequality/) | Реализует оператор !=. |

### См. также

* class [Surface](../surface/)
* interface [ICurvePolygon](../icurvepolygon/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


