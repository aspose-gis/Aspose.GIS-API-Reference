---
title: "Geometry.GetBuffer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Вычисляет буферную область вокруг этой геометрии"
type: docs
weight: 210
url: /ru/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Вычисляет буферную область вокруг этой геометрии.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| distance | Double | Ширина буферной области. |
| quadrantSegments | Int32 | Количество сегментов, используемых для аппроксимации 90‑градусного изгиба. Чем больше это число, тем лучше получается аппроксимация кривых. По умолчанию — 30. |

### Возвращаемое значение

Геометрия, представляющая все точки, находящиеся на заданном расстоянии от этой геометрии. Тип результата — либо [`Null`](../null/), либо [`IPolygon`](../../ipolygon/), либо [`IMultiPolygon`](../../imultipolygon/).

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Эта геометрия недействительна таким образом, что операция не может быть выполнена. |
| ArgumentOutOfRangeException | Количество сегментов квадранта меньше или равно 0. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


