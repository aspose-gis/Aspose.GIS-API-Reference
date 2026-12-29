---
title: "IGeometry.Difference"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Вычитает указанную геометрию из этой геометрии"
type: docs
weight: 170
url: /ru/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


