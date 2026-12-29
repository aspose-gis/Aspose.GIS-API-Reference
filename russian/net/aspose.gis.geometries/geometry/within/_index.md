---
title: "Geometry.Within"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, находится ли эта геометрия внутри заданного экстента"
type: docs
weight: 450
url: /ru/net/aspose.gis.geometries/geometry/within/
---
## Within(Extent) {#within}

Определяет, находится ли эта геометрия внутри указанной области.

```csharp
public bool Within(Extent extent)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| область | Область | Область. |

### Возвращаемое значение

`true`, если эта геометрия находится внутри экстента; `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Определяет, находится ли эта геометрия внутри указанной геометрии.

```csharp
public bool Within(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true`, если эта геометрия "spatially within" другой геометрии. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, находится ли одна геометрия внутри другой с точки зрения матрицы пересечения DE-9IM. Одна геометрия находится внутри другой, если другая геометрия содержит каждую точку первой и их внутренности пересекаются. Этот метод эквивалентен:

```csharp
this.Relate(other, "T*F**F***");
```

Смотрите спецификацию OpenGIS Simple Features для получения более подробной информации о DE-9IM и отношении "spatially within".

### См. также

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


