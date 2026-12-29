---
title: "Extent.Contains"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Extent. Определяет, содержит ли этот экстент координату, определённую аргументами."
type: docs
weight: 120
url: /ru/net/aspose.gis/extent/contains/
---
## Contains(double, double) {#contains_2}

Определяет, содержит ли эта область координату, определённую аргументами.

```csharp
public bool Contains(double x, double y)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | X координаты. |
| y | Double | Y координаты. |

### Возвращаемое значение

Значение, указывающее, находится ли координата внутри ограничивающего прямоугольника.

## Примечания

Координаты, расположенные на границах этого [`Extent`](../), считаются содержащимися в этом [`Extent`](../).

### См. также

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(Extent) {#contains}

Определяет, содержит ли эта область аргумент.

```csharp
public bool Contains(Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| область | Область | Другой extent. |

### Возвращаемое значение

Значение, указывающее, содержит ли эта область аргумент.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) этого extent и аргумента оба не `null` и не равны друг другу. |

## Примечания

Координаты, расположенные на границах этого [`Extent`](../), считаются содержащимися в этом [`Extent`](../). По этой причине равные области считаются содержащими друг друга.

### См. также

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Contains(IGeometry) {#contains_1}

Определяет, содержит ли эта область аргумент.

```csharp
public bool Contains(IGeometry geometry)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| геометрия | IGeometry | Геометрия для проверки включения. |

### Возвращаемое значение

Значение, указывающее, содержит ли эта область аргумент.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) этого extent и аргумента оба не `null` и не равны друг другу. |

## Примечания

Координаты, расположенные на границах этого [`Extent`](../), считаются содержащимися в этом [`Extent`](../).

### См. также

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


