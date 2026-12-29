---
title: "Структура Measurement"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Структура Aspose.Gis.Rendering.Measurement. Число, указывающее измерение рендеринга"
type: docs
weight: 4190
url: /ru/net/aspose.gis.rendering/measurement/
---
## Measurement structure

Число, указывающее измерение рендеринга.

```csharp
public struct Measurement
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Measurement](measurement/)(double, Unit) | Создаёт новый экземпляр. |

## Свойства

| Имя | Описание |
| --- | --- |
| static [Zero](../../aspose.gis.rendering/measurement/zero/) { get; } | Измерение нулевой длины. |
| [Unit](../../aspose.gis.rendering/measurement/unit/) { get; } | Единица измерения. |
| [Value](../../aspose.gis.rendering/measurement/value/) { get; } | Число, указывающее длину измерения. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Inches](../../aspose.gis.rendering/measurement/inches/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в дюймах. |
| static [MapUnits](../../aspose.gis.rendering/measurement/mapunits/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в единицах пространственной привязки карт. |
| static [MetersOnEarth](../../aspose.gis.rendering/measurement/metersonearth/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в метрах на Земле. |
| static [Millimeters](../../aspose.gis.rendering/measurement/millimeters/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в миллиметрах. |
| static [Pixels](../../aspose.gis.rendering/measurement/pixels/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в пикселях. |
| static [Points](../../aspose.gis.rendering/measurement/points/)(double) | Возвращает новый экземпляр `Measurement`, представляющий длину в пунктах. |
| override [ToString](../../aspose.gis.rendering/measurement/tostring/)() | Возвращает этот экземпляр, преобразованный в строку. |
| [operator /](../../aspose.gis.rendering/measurement/op_division/) | Разделить измерение на коэффициент. |
| [implicit operator](../../aspose.gis.rendering/measurement/op_implicit/) | Возвращает новый экземпляр `Measurement`, представляющий длину в пикселях. |
| [operator *](../../aspose.gis.rendering/measurement/op_multiply/) | Умножить измерение на коэффициент. |

### См. также

* namespace [Aspose.Gis.Rendering](../../aspose.gis.rendering/)
* assembly [Aspose.GIS](../../)


