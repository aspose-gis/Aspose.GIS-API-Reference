---
title: "GeoGenerator.ProduceStars"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoGenerator. Создаёт массив звёзд, все они находятся внутри заданного экстента"
type: docs
weight: 40
url: /ru/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Создаёт массив звёзд, все они находятся в пределах заданного диапазона.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Extent | Указанная область (см. [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Параметры создания полигонов (см. [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Возвращаемое значение

Массив звёзд (см. перечисление [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество звёзд должно быть больше одного. |
| NullReferenceException | Extent должен иметь значение (не быть NULL) |
| ArgumentException | Минимальная и максимальная длины должны быть различны и больше 3 |
| ArgumentException | Максимальная длина должна быть больше минимальной |

### См. также

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


