---
title: "Интерфейс ICircularString"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Интерфейс Aspose.Gis.Geometries.ICircularString. Многовершинная кривая с круговой интерполяцией между точками."
type: docs
weight: 2740
url: /ru/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Многовершинная кривая с круговой интерполяцией между точками.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Методы

| Имя | Описание |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Получает редактируемую копию этой геометрии. |

## Примечания

`CircularString` состоит из одного или более сегментов круговых дуг, соединённых конец к концу. Первые три точки определяют первый сегмент. Первая точка является начальной точкой дуги. Вторая точка — любая промежуточная точка дуги, отличная от начальной и конечной. Третья точка — конечная точка дуги. Последующие дуги определяются только их промежуточными и конечными точками, поскольку начальная точка подразумевается как конечная точка предыдущего сегмента.

### См. также

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


