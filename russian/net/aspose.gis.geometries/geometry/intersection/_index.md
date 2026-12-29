---
title: "Geometry.Intersection"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Строит пересечение этой геометрии с указанной геометрией"
type: docs
weight: 270
url: /ru/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


