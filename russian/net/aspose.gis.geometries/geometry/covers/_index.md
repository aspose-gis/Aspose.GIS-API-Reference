---
title: "Geometry.Covers"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, покрывает ли эта геометрия указанную геометрию"
type: docs
weight: 160
url: /ru/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Определяет, покрывает ли эта геометрия указанную геометрию.

```csharp
public bool Covers(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "spatially covers" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, покрывает ли одна геометрия другую с точки зрения матрицы пересечения DE-9IM. Одна геометрия покрывает другую, если она содержит каждую точку другой геометрии. Этот метод похож на [`SpatiallyContains`](../../igeometry/spatiallycontains/), но возвращает `true` чаще, поскольку не различает внутренние и граничные точки. Таким образом, если геометрия A лежит на границе геометрии B, [`SpatiallyContains`](../../igeometry/spatiallycontains/) возвращает `false`, тогда как этот метод возвращает `true`. Этот метод эквивалентен:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### См. также

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


