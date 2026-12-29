---
title: "IGeometry.Touches"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IGeometry. Определяет, соприкасаются ли эта геометрия и указанная геометрия"
type: docs
weight: 360
url: /ru/net/aspose.gis.geometries/igeometry/touches/
---
## IGeometry.Touches method

Определяет, соприкасаются ли эта геометрия и указанная геометрия.

```csharp
public bool Touches(IGeometry other)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| другой | IGeometry | Геометрия. |

### Возвращаемое значение

`true` если эта геометрия "spatially touches" другую геометрию. `false` в противном случае.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Одна из геометрий недействительна таким образом, что операцию нельзя завершить. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) геометрий не эквивалентны. Вы можете использовать [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) для преобразования геометрий к одной системе пространственных ссылок. |

## Примечания

Этот метод проверяет, соприкасаются ли геометрии друг с другом с точки зрения матрицы пересечения DE-9IM. Две геометрии соприкасаются, если у них есть хотя бы одна общая граничная точка, но нет внутренних точек. То есть: два [`LineString`](../../linestring/) соприкасаются, если они делят конечную точку, но не делят сегмент; два полигона соприкасаются, если они делят часть внешнего или внутреннего кольца, но их внутренности не перекрываются. Этот метод эквивалентен:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

См. спецификацию OpenGIS Simple Features Specification для получения более подробной информации о DE-9IM и отношении "spatially touches".

### См. также

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


