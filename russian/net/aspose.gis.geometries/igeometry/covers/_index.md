---
title: "IGeometry.Covers"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Определяет, покрывает ли эта геометрия указанную геометрию"
type: docs
weight: 150
url: /ru/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, покрывает ли одна геометрия другую с точки зрения матрицы пересечения DE-9IM. Одна геометрия покрывает другую, если она содержит каждую точку другой геометрии. Этот метод похож на [`SpatiallyContains`](../spatiallycontains/), но возвращает `true` чаще, поскольку не различает внутренние и граничные точки. Таким образом, если геометрия A находится на границе геометрии B, [`SpatiallyContains`](../spatiallycontains/) возвращает `false`, тогда как этот метод возвращает `true`. Этот метод эквивалентен:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### См. также

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


