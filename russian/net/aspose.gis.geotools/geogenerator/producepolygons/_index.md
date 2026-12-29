---
title: "GeoGenerator.ProducePolygons"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoGenerator. Создает новый перечислитель IPolygon с заданным количеством случайных элементов, все из которых находятся в заданном экстенте"
type: docs
weight: 30
url: /ru/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Создаёт новый перечислитель IPolygon с заданным числом случайных элементов, все они находятся в пределах заданного диапазона.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Extent | Указанная область (см. [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Параметры создания полигонов (см. [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Возвращаемое значение

Массив полигонов (см. перечисление [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество полигонов должно быть больше одного. |
| NullReferenceException | Extent должен иметь значение (не быть NULL) |
| ArgumentException | Минимальная и максимальная длина должны быть различны и больше 0 |
| ArgumentException | Максимальная длина должна быть больше минимальной |

### См. также

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


