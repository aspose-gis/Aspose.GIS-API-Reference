---
title: "GeoGenerator.ProducePoints"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoGenerator. Создаёт массив точек, принадлежащих указанной области"
type: docs
weight: 20
url: /ru/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Создаёт массив точек, принадлежащих указанной области.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Extent | Указанная область (см. [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Параметры создания точек (см. [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Возвращаемое значение

Массив точек (см. перечисление [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество точек должно быть больше одного. |
| NullReferenceException | Extent должен иметь значение (не быть NULL). |

### См. также

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


