---
title: "Geometry.GetDistanceTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Вычисляет минимальное расстояние между этой геометрией и указанной геометрией."
type: docs
weight: 240
url: /ru/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Вычисляет минимальное расстояние между этой геометрией и указанной геометрией.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия, до которой нужно найти расстояние. |

### Возвращаемое значение

Если обе геометрии не являются [`IsEmpty`](../isempty/), возвращается расстояние между ближайшими точками геометрий. Если хотя бы одна геометрия пуста, возвращается -1.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


