---
title: "Geometry.SpatiallyEquals"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Geometry. Определяет, является ли эта геометрия пространственно равной указанной геометрии"
type: docs
weight: 370
url: /ru/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Определяет, равна ли эта геометрия пространственно указанной геометрии.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "spatially equals" указанной геометрии. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет равенство с точки зрения матрицы пересечения DE-9IM. Он не зависит от порядка компонентов (например, порядка внутренних колец в полигоне), значений Z и M. По сути, он проверяет, что две геометрии занимают одно и то же "пространство" при проекции на двумерное пространство. Этот метод эквивалентен:

```csharp
this.Relate(other, "T*F**FFF*");
```

Смотрите спецификацию OpenGIS Simple Features Specification для получения более подробной информации о DE-9IM.

### См. также

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


