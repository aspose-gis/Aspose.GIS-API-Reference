---
title: "Geometry.SpatiallyContains"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, содержит ли эта геометрия пространственно указанную геометрию"
type: docs
weight: 360
url: /ru/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

Определяет, содержит ли эта геометрия пространственно указанную геометрию.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "spatially contains" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, содержит ли одна геометрия другую с точки зрения матрицы пересечения DE-9IM. Этот метод эквивалентен:

```csharp
other.Within(this);
```

### См. также

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


