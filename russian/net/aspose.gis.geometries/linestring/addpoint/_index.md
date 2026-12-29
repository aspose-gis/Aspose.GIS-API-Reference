---
title: "LineString.AddPoint"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод LineString. Добавляет точку в конец линии"
type: docs
weight: 110
url: /ru/net/aspose.gis.geometries/linestring/addpoint/
---
## AddPoint(IPoint) {#addpoint}

Добавляет точку в конец линии.

```csharp
public void AddPoint(IPoint point)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| точка | IPoint | Точка для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Аргумент пуст (его [`IsEmpty`](../../igeometry/isempty/) равно `true`). |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) этой геометрии и [`SpatialReferenceSystem`](../spatialreferencesystem/) аргумента оба не `null` и не равны друг другу.` |

### См. также

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double) {#addpoint_1}

Добавляет точку в конец линии.

```csharp
public void AddPoint(double x, double y)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | Значение координаты X. |
| y | Double | Значение координаты Y. |

### См. также

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double) {#addpoint_2}

Добавляет точку в конец линии.

```csharp
public void AddPoint(double x, double y, double z)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | Значение координаты X. |
| y | Double | Значение координаты Y. |
| z | Double | Значение координаты Z. |

### См. также

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)

---

## AddPoint(double, double, double, double) {#addpoint_3}

Добавляет точку в конец линии.

```csharp
public void AddPoint(double x, double y, double z, double m)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| x | Double | Значение координаты X. |
| y | Double | Значение координаты Y. |
| z | Double | Значение координаты Z. |
| m | Double | Значение координаты M. |

### См. также

* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


