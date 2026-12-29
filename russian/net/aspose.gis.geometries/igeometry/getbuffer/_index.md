---
title: "IGeometry.GetBuffer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Вычисляет буферную область вокруг этой геометрии"
type: docs
weight: 200
url: /ru/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Вычисляет буферную область вокруг этой геометрии.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| distance | Double | Ширина буферной области (в единицах пространственной ссылки). |
| quadrantSegments | Int32 | Количество сегментов, используемых для аппроксимации 90‑градусного изгиба. Чем больше это число, тем лучше получается аппроксимация кривых. По умолчанию — 30. |

### Возвращаемое значение

Геометрия, представляющая все точки, находящиеся на расстоянии, не превышающем заданное, от этой геометрии. Тип результата может быть либо [`Null`](../../geometry/null/), либо [`IPolygon`](../../ipolygon/), либо [`IMultiPolygon`](../../imultipolygon/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |
| ArgumentOutOfRangeException | Количество сегментов квадранта меньше или равно 0. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


