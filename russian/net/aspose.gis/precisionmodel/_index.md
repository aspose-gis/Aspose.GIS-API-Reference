---
title: "Класс PrecisionModel"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.PrecisionModel класс. PrecisionModel указывает количество значимых цифр в координате"
type: docs
weight: 3700
url: /ru/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` указывает количество значимых цифр в координате.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Возвращает точную модель точности. Согласно точной модели точности все цифры в значении типа double являются значимыми. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Возвращает значение, указывающее, является ли эта модель точности точной. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Возвращает значение, указывающее, выполняет ли эта модель точности округление. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Возвращает количество значимых цифр в модели точности, если она выполняет округление. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Возвращает модель точности с округлением. Согласно модели точности с округлением только ограниченное количество цифр является значимым. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Указывает, равен ли текущий объект другому объекту того же типа. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Указывает, равен ли текущий объект другому объекту того же типа. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Служит функцией хеширования по умолчанию. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Реализует оператор ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Реализует оператор !=. |

## Примечания

Существует два типа PrecisionModel: Exact `PrecisionModel` (все цифры значимы); Rounded `PrecisionModel` (некоторые цифры значимы). `PrecisionModel` можно установить для [`VectorLayer`](../vectorlayer/) через [`DriverOptions`](../driveroptions/) чтобы округлять координаты при записи или чтении геометрий.

### См. также

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


