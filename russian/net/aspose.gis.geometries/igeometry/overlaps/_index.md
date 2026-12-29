---
title: "IGeometry.Overlaps"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Определяет, перекрывается ли эта геометрия с указанной геометрией"
type: docs
weight: 280
url: /ru/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

Определяет, перекрывается ли эта геометрия с указанной геометрией.

```csharp
public bool Overlaps(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true`, если эта геометрия "spatially overlaps" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, перекрываются ли геометрии с точки зрения матрицы пересечений DE-9IM. Две геометрии перекрываются, если у них есть некоторые, но не все внутренние точки общие, и пересечение геометрий имеет ту же размерность, что и сами геометрии. Для двух геометрий типа Point или двух геометрий типа Surface этот метод эквивалентен:

```csharp
this.Relate(other, "T*T***T**");
```

Для двух геометрий типа Line этот метод эквивалентен:

```csharp
this.Relate(other, "1*T***T**");
```

Для двух геометрий с неравным [`Dimension`](../dimension/) этот метод всегда возвращает `false`. См. спецификацию OpenGIS Simple Features для получения более подробной информации о DE-9IM и отношении «spatially overlaps».

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


