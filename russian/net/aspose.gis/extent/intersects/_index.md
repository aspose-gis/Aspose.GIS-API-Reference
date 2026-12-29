---
title: "Extent.Intersects"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Extent. Определяет, пересекается ли этот extent с аргументом"
type: docs
weight: 190
url: /ru/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Определяет, пересекается ли эта область с аргументом.

```csharp
public bool Intersects(Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| область | Область | Другой extent. |

### Возвращаемое значение

Значение, указывающее, пересекается ли этот extent с аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) этого extent и аргумента оба не `null` и не равны друг другу. |

### См. также

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Определяет, пересекается ли эта область с аргументом.

```csharp
public bool Intersects(IGeometry geometry)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| геометрия | IGeometry | Геометрия для проверки пересечения |

### Возвращаемое значение

Значение, указывающее, пересекается ли этот extent с аргументом.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) этого extent и аргумента оба не `null` и не равны друг другу. |

### См. также

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


