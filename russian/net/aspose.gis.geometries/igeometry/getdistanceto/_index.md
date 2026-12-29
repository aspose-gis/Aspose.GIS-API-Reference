---
title: "IGeometry.GetDistanceTo"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Вычисляет минимальное расстояние между этой геометрией и указанной геометрией"
type: docs
weight: 230
url: /ru/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


