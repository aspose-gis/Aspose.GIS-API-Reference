---
title: "IGeometry.Intersection"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Создаёт пересечение между этой геометрией и указанной геометрией"
type: docs
weight: 260
url: /ru/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

Создает пересечение между этой геометрией и указанной геометрией.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия для вычисления пересечения. |

### Возвращаемое значение

Геометрия, представляющая пересечение этой геометрии и аргумента. Результирующая геометрия содержит набор точек, присутствующих как в этой геометрии, так и в аргументе.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | *other* равно `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


