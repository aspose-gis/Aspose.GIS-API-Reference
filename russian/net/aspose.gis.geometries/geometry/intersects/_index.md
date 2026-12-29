---
title: "Geometry.Intersects"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, пересекает ли эта геометрия указанную область"
type: docs
weight: 280
url: /ru/net/aspose.gis.geometries/geometry/intersects/
---
## Intersects(Extent) {#intersects}

Определяет, пересекает ли эта геометрия указанную область.

```csharp
public bool Intersects(Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| область | Область | Область. |

### Возвращаемое значение

`true` если эта геометрия пересекает область; `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Определяет, пересекаются ли эта геометрия и указанная геометрия.

```csharp
public bool Intersects(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "пространственно пересекает" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод эквивалентен:

```csharp
!this.Disjoint(other);
```

Это отрицание [`Disjoint`](../../igeometry/disjoint/). См. [`Disjoint`](../../igeometry/disjoint/) для получения более подробной информации.

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


