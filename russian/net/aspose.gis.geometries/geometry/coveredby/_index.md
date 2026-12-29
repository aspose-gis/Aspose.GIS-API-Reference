---
title: "Geometry.CoveredBy"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, покрывается ли эта геометрия указанной геометрией"
type: docs
weight: 150
url: /ru/net/aspose.gis.geometries/geometry/coveredby/
---
## Geometry.CoveredBy method

Определяет, покрывается ли эта геометрия указанной геометрией.

```csharp
public bool CoveredBy(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "пространственно покрывается" другой геометрией. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, покрывается ли одна геометрия другой с точки зрения матрицы пересечения DE-9IM. Этот метод эквивалентен:

```csharp
other.Covers(this);
```

### См. также

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


