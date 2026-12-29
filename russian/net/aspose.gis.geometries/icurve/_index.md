---
title: "Интерфейс ICurve"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Geometries.ICurve интерфейс. Интерфейс для типа ICurve представляет собой последовательность точек"
type: docs
weight: 2760
url: /ru/net/aspose.gis.geometries/icurve/
---
## ICurve interface

Интерфейс для типа ICurve `ICurve` представляет собой последовательность точек.

```csharp
public interface ICurve : IGeometry
```

## Свойства

| Имя | Описание |
| --- | --- |
| [EndPoint](../../aspose.gis.geometries/icurve/endpoint/) { get; } | Возвращает копию конечной точки кривой. |
| [IsClosed](../../aspose.gis.geometries/icurve/isclosed/) { get; } | Возвращает значение, указывающее, замкнута ли кривая. Кривая считается замкнутой, если её начальная точка равна конечной. |
| [StartPoint](../../aspose.gis.geometries/icurve/startpoint/) { get; } | Возвращает копию начальной точки кривой. |

## Методы

| Имя | Описание |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icurve/toeditable/)() | Получает редактируемую копию этой геометрии. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry)() | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию. |
| [ToLinearGeometry](../../aspose.gis.geometries/icurve/tolineargeometry/#tolineargeometry_1)(double) | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`. |

### См. также

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


