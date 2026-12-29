---
title: "Geometry.SymDifference"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Строит симметричную разность между этой геометрией и указанной геометрией"
type: docs
weight: 380
url: /ru/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Создает симметричную разность между этой геометрией и указанной геометрией.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия для вычисления симметричной разности. |

### Возвращаемое значение

Геометрия, представляющая симметричную разность этой геометрии и аргумента. Результирующая геометрия содержит набор точек, присутствующих в одной из геометрий, но не присутствующих в обеих.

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


