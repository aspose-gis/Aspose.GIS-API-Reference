---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SpatialReferenceSystemTransformation. Преобразует геометрию из исходной системы пространственных ссылок в целевую систему пространственных ссылок"
type: docs
weight: 40
url: /ru/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Преобразует геометрию из исходной системы пространственных координат в целевую систему пространственных координат.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| геометрия | IGeometry | Геометрия для преобразования. |

### Возвращаемое значение

Новая геометрия в целевой системе пространственных ссылок.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Геометрия равна `null`. |
| ArgumentException | Геометрия [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) не `null` и не эквивалентна [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Преобразование не удалось. |

### См. также

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)


