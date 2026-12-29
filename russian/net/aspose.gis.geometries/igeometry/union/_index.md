---
title: "IGeometry.Union"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Объединяет эту геометрию с указанной геометрией"
type: docs
weight: 370
url: /ru/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

Объединяет эту геометрию и указанную геометрию.

```csharp
public IGeometry Union(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия для объединения. |

### Возвращаемое значение

Геометрия, представляющая объединение этой геометрии и аргумента. Результирующая геометрия содержит набор точек, присутствующих в этой геометрии или в аргументе.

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


