---
title: "Geometry.Difference"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Вычитает указанную геометрию из этой геометрии"
type: docs
weight: 180
url: /ru/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Вычитает указанную геометрию из этой геометрии.

```csharp
public IGeometry Difference(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия для вычитания. |

### Возвращаемое значение

Геометрия, представляющая разность этой геометрии и аргумента. Полученная геометрия содержит набор точек, присутствующих в этой геометрии, но отсутствующих в аргументе.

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


