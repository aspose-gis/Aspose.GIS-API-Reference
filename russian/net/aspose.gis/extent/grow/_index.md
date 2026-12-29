---
title: "Extent.Grow"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Extent. Увеличивает этот экстент так, чтобы он включал аргумент."
type: docs
weight: 160
url: /ru/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Увеличивает эту область так, чтобы она включала аргумент.

```csharp
public void Grow(Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| область | Область | Другой экстент. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) этого extent и аргумента оба не `null` и не равны друг другу. |

## Примечания

Если [`SpatialReferenceSystem`](../spatialreferencesystem/) этой SRS равно `null`, то она обновляется SRS аргумента.

### См. также

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Увеличивает эту область так, чтобы она включала указанную точку.

```csharp
public void Grow(double x, double y)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | Координата X для включения. |
| y | Double | Координата Y для включения. |

### См. также

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


