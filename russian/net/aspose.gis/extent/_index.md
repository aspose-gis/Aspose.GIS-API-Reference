---
title: "Класс Extent"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Extent. Двумерный пространственный ограничивающий прямоугольник"
type: docs
weight: 1610
url: /ru/net/aspose.gis/extent/
---
## Extent class

Двумерный пространственный ограничивающий прямоугольник.

```csharp
public class Extent : IEquatable<Extent>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Extent](extent/#constructor)() | Создаёт новый экземпляр. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Создаёт новый экземпляр. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Центр ограничивающего прямоугольника. |
| [Height](../../aspose.gis/extent/height/) { get; } | Высота ограничивающего прямоугольника. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Определяет, является ли этот `Extent` действительным. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) связанная с этим ограничивающим прямоугольником. Может быть `null`, если [`SpatialReferenceSystem`](./spatialreferencesystem/) неизвестна. Используйте [`GetTransformed`](./gettransformed/) для преобразования ограничивающего прямоугольника между различными системами пространственных ссылок. |
| [Width](../../aspose.gis/extent/width/) { get; } | Ширина области. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Максимальное значение координаты X. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Минимальное значение координаты X. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Максимальное значение координаты Y. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Минимальное значение координаты Y. |

## Методы

| Имя | Описание |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Создаёт клон этого экземпляра. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Определяет, содержит ли эта область аргумент. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Определяет, содержит ли эта область аргумент. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Определяет, содержит ли эта область координату, определённую аргументами. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Указывает, равен ли текущий объект другому объекту того же типа. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Определяет, равен ли указанный объект текущему объекту. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Возвращает новую область в указанной [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/), содержащую эту область. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Увеличивает эту область так, чтобы она включала аргумент. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Увеличивает эту область так, чтобы она включала указанную точку. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Увеличивает эту область вдоль оси X так, чтобы она включала указанное значение. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Увеличивает эту область вдоль оси Y так, чтобы она включала указанное значение. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Определяет, пересекается ли эта область с аргументом. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Определяет, пересекается ли эта область с аргументом. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Меняет местами [`XMin`](./xmin/) и [`XMax`](./xmax/), если [`Width`](./width/) отрицательна, и [`YMin`](./ymin/) и [`YMax`](./ymax/), если [`Height`](./height/) отрицательна. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Преобразует эту область в прямоугольный полигон, представляющий её. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Возвращает строку, представляющую текущий объект. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Реализует оператор '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Реализует оператор '!='. |

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


