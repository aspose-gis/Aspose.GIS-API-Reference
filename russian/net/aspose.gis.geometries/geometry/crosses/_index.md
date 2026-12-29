---
title: "Geometry.Crosses"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, пересекаются ли эта геометрия и указанная геометрия."
type: docs
weight: 170
url: /ru/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Определяет, пересекаются ли эта геометрия и указанная геометрия.

```csharp
public bool Crosses(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true`, если эта геометрия "пространственно пересекает" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, пересекаются ли геометрии с точки зрения матрицы пересечения DE-9IM. Две геометрии пересекаются, если у них есть некоторые, но не все внутренние точки общие, и размерность пересечения меньше размерности хотя бы одной из геометрий. То есть: два [`LineString`](../../linestring/) пересекаются, если они образуют букву 'X', а `LineString` и [`Polygon`](../../polygon/) пересекаются, если `LineString` проходит через внутренность `Polygon`. См. спецификацию OpenGIS Simple Features для получения более подробной информации о DE-9IM и отношении "пространственно пересекает".

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


