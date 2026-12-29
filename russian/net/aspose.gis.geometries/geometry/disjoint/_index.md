---
title: "Geometry.Disjoint"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, является ли эта геометрия разобщённой с указанной геометрией"
type: docs
weight: 190
url: /ru/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Определяет, не пересекается ли эта геометрия с указанной геометрией.

```csharp
public bool Disjoint(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "spatially disjoint" от другой геометрии. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, являются ли геометрии разобщёнными с точки зрения матрицы пересечения DE-9IM. По сути, он проверяет, что две геометрии не имеют общих точек. Этот метод эквивалентен:

```csharp
this.Relate(other, "FF*FF****");
```

Смотрите спецификацию OpenGIS Simple Features Specification для получения более подробной информации о DE-9IM.

### См. также

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


