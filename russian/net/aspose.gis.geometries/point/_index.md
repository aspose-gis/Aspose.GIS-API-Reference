---
title: "Класс Point"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Geometries.Point класс. Точка представляет собой единственное местоположение в координатном пространстве"
type: docs
weight: 2970
url: /ru/net/aspose.gis.geometries/point/
---
## Point class

`Point` представляет собой единственное местоположение в координатном пространстве.

```csharp
public class Point : Geometry, IPoint
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Point](point/#constructor)() | Инициализирует новый экземпляр класса `Point`. |
| [Point](point/#constructor_1)(IPoint) | Инициализирует новый экземпляр класса `Point`. |
| [Point](point/#constructor_2)(double, double) | Инициализирует новый экземпляр класса `Point`. |
| [Point](point/#constructor_3)(double, double, double) | Инициализирует новый экземпляр класса `Point`. |
| [Point](point/#constructor_4)(double, double, double, double) | Инициализирует новый экземпляр класса `Point`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [CoordinateDimension](../../aspose.gis.geometries/geometry/coordinatedimension/) { get; } | Возвращает количество координатных измерений для этой [`Geometry`](../geometry/). |
| override [Dimension](../../aspose.gis.geometries/point/dimension/) { get; } | Возвращает топологическое измерение этой [`Geometry`](../geometry/). |
| override [GeometryType](../../aspose.gis.geometries/point/geometrytype/) { get; } | Получает тип геометрии. |
| virtual [HasCurveGeometry](../../aspose.gis.geometries/geometry/hascurvegeometry/) { get; } | Получает значение, указывающее, является ли эта геометрия или содержит кривую (не линейную) геометрию. |
| override [HasM](../../aspose.gis.geometries/point/hasm/) { get; set; } | Возвращает значение, указывающее, имеет ли этот экземпляр координату M. |
| override [HasZ](../../aspose.gis.geometries/point/hasz/) { get; set; } | Получает значение, указывающее, имеет ли этот экземпляр координату Z. |
| virtual [IsEmpty](../../aspose.gis.geometries/geometry/isempty/) { get; } | Получает значение, указывающее, пуст ли этот экземпляр. |
| [IsSimple](../../aspose.gis.geometries/geometry/issimple/) { get; } | Получает значение, указывающее, является ли этот экземпляр простым с точки зрения SFA. |
| [IsValid](../../aspose.gis.geometries/geometry/isvalid/) { get; } | Получает значение, указывающее, является ли этот экземпляр действительным. |
| [M](../../aspose.gis.geometries/point/m/) { get; set; } | Получает или задает значение для координаты m. |
| override [SpatialReferenceSystem](../../aspose.gis.geometries/point/spatialreferencesystem/) { get; set; } | Получает SpatialReferenceSystem этого экземпляра. Это свойство может быть `null`, если SpatialReferenceSystem неизвестна. Присвоение нового SpatialReferenceSystem не выполнит преобразование координат, изменится только ссылка. |
| [X](../../aspose.gis.geometries/point/x/) { get; set; } | Получает или задает значение для координаты x. |
| [Y](../../aspose.gis.geometries/point/y/) { get; set; } | Получает или задает значение для координаты y. |
| [Z](../../aspose.gis.geometries/point/z/) { get; set; } | Получает или задает значение для координаты z. |

## Методы

| Имя | Описание |
| --- | --- |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)() | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsBinary](../../aspose.gis.geometries/geometry/asbinary/)(WkbVariant) | Преобразует эту геометрию в её представление Well-Known Binary. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsImage](../../aspose.gis.geometries/geometry/asimage/)(string, Measurement, Measurement, Renderer, VectorSymbolizer) | Экспортирует эту геометрию в изображение. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)() | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant) | Преобразует эту геометрию в её представление Well-Known Text. |
| [AsText](../../aspose.gis.geometries/geometry/astext/)(WktVariant, NumericFormat) | Преобразует эту геометрию в её представление Well-Known Text. |
| override [Clone](../../aspose.gis.geometries/point/clone/)() | Создаёт клон этого экземпляра. |
| [CoveredBy](../../aspose.gis.geometries/geometry/coveredby/)(IGeometry) | Определяет, покрывается ли эта геометрия указанной геометрией. |
| [Covers](../../aspose.gis.geometries/geometry/covers/)(IGeometry) | Определяет, покрывает ли эта геометрия указанную геометрию. |
| [Crosses](../../aspose.gis.geometries/geometry/crosses/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Difference](../../aspose.gis.geometries/geometry/difference/)(IGeometry) | Вычитает указанную геометрию из этой геометрии. |
| [Disjoint](../../aspose.gis.geometries/geometry/disjoint/)(IGeometry) | Определяет, не пересекается ли эта геометрия с указанной геометрией. |
| [Equals](../../aspose.gis.geometries/point/equals/#equals)(IPoint) | Указывает, равен ли текущий объект другому объекту того же типа. |
| override [Equals](../../aspose.gis.geometries/point/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| [GetArea](../../aspose.gis.geometries/geometry/getarea/)() | Вычисляет площадь этой геометрии. |
| [GetBuffer](../../aspose.gis.geometries/geometry/getbuffer/)(double, int) | Вычисляет буферную область вокруг этой геометрии. |
| [GetCentroid](../../aspose.gis.geometries/geometry/getcentroid/)() | Вычисляет центр тяжести этой геометрии. |
| [GetConvexHull](../../aspose.gis.geometries/geometry/getconvexhull/)() | Вычисляет выпуклую оболочку этой геометрии. |
| [GetDistanceTo](../../aspose.gis.geometries/geometry/getdistanceto/)(IGeometry) | Вычисляет минимальное расстояние между этой геометрией и указанной геометрией. |
| [GetExtent](../../aspose.gis.geometries/geometry/getextent/)() | Вычисляет и возвращает ограничивающий охват этой геометрии. |
| override [GetHashCode](../../aspose.gis.geometries/point/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [GetLength](../../aspose.gis.geometries/geometry/getlength/)() | Вычисляет длину этой геометрии. |
| [Intersection](../../aspose.gis.geometries/geometry/intersection/)(IGeometry) | Создает пересечение между этой геометрией и указанной геометрией. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(Extent) | Определяет, пересекает ли эта геометрия указанную область. |
| [Intersects](../../aspose.gis.geometries/geometry/intersects/)(IGeometry) | Определяет, пересекаются ли эта геометрия и указанная геометрия. |
| [Overlaps](../../aspose.gis.geometries/geometry/overlaps/)(IGeometry) | Определяет, перекрывается ли эта геометрия с указанной геометрией. |
| [Relate](../../aspose.gis.geometries/geometry/relate/)(IGeometry, string) | Определяет, соответствует ли матрица пересечения DE-9IM этой геометрии и указанной геометрии предоставленному шаблону. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/geometry/replacepolygonsbylines/)() | Получает полигоны, представленные в виде линий этой геометрии. |
| [RoundM](../../aspose.gis.geometries/geometry/roundm/)(int) | Округляет координату M до указанного количества знаков после запятой. |
| [RoundXY](../../aspose.gis.geometries/geometry/roundxy/)(int) | Округляет координаты X и Y до указанного количества знаков после запятой. |
| [RoundZ](../../aspose.gis.geometries/geometry/roundz/)(int) | Округляет координату Z до указанного количества знаков после запятой. |
| override [SetEmpty](../../aspose.gis.geometries/point/setempty/)() | Делает эту [`Geometry`](../geometry/) пустой. |
| [SpatiallyContains](../../aspose.gis.geometries/geometry/spatiallycontains/)(IGeometry) | Определяет, содержит ли эта геометрия пространственно указанную геометрию. |
| [SpatiallyEquals](../../aspose.gis.geometries/geometry/spatiallyequals/)(IGeometry) | Определяет, равна ли эта геометрия пространственно указанной геометрии. |
| [SymDifference](../../aspose.gis.geometries/geometry/symdifference/)(IGeometry) | Создает симметричную разность между этой геометрией и указанной геометрией. |
| [ToEditable](../../aspose.gis.geometries/point/toeditable/#toeditable_1)() | Получает редактируемую копию этой геометрии. (2 метода) |
| [ToEditable&lt;T&gt;](../../aspose.gis.geometries/geometry/toeditable/)() | Получает редактируемую копию этой геометрии. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)() | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию. |
| [ToLinearGeometry](../../aspose.gis.geometries/geometry/tolineargeometry/)(double) | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`. |
| override [ToString](../../aspose.gis.geometries/geometry/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [ToSvg](../../aspose.gis.geometries/geometry/tosvg/)(Extent) | Преобразует эту геометрию в представление Svg. |
| [Touches](../../aspose.gis.geometries/geometry/touches/)(IGeometry) | Определяет, соприкасаются ли эта геометрия и указанная геометрия. |
| [Union](../../aspose.gis.geometries/geometry/union/)(IGeometry) | Объединяет эту геометрию и указанную геометрию. |
| [Within](../../aspose.gis.geometries/geometry/within/)(Extent) | Определяет, находится ли эта геометрия внутри указанной области. |
| [Within](../../aspose.gis.geometries/geometry/within/)(IGeometry) | Определяет, находится ли эта геометрия внутри указанной геометрии. |
| [operator ==](../../aspose.gis.geometries/point/op_equality/) | Реализует оператор ==. |
| [operator !=](../../aspose.gis.geometries/point/op_inequality/) | Реализует оператор !=. |

### См. также

* class [Geometry](../geometry/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


