---
title: "Класс NumericFormat"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.NumericFormat. NumericFormat используется для форматирования обычных числовых типов в тексте"
type: docs
weight: 3440
url: /ru/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` используется для форматирования обычных числовых типов в тексте.

```csharp
public abstract class NumericFormat
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Преобразует и пытается гарантировать, что числовое значение, преобразованное в строку, будет обратно разобрано в то же числовое значение. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Преобразует число в фиксированное представление без экспоненциальной нотации. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Преобразует число в более компактную форму — фиксированную или экспоненциальную нотацию, в зависимости от типа числа и наличия спецификатора точности. Рекомендуется к использованию. |

## Примечания

Существует три типа `NumericFormat`: General — фиксированная или экспоненциальная нотация. Некоторые цифры являются значимыми. RoundTrip — фиксированная или экспоненциальная нотация. Максимальное количество значимых цифр. Flat — фиксированная нотация. Некоторые цифры являются значимыми.  `NumericFormat` можно установить для [`IGeometry`](../../aspose.gis.geometries/igeometry/) через [`AsText`](../../aspose.gis.geometries/igeometry/astext/), чтобы указать числовой формат при преобразовании геометрии в её представление Well-Known Text (WKT).

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


