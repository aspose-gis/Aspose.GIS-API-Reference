---
title: "GeoGenerator.ProduceLines"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод GeoGenerator. Создает новый перечислитель ILineString с заданным количеством случайных элементов, все из которых находятся в заданном экстенте"
type: docs
weight: 10
url: /ru/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Создаёт новый перечислитель ILineString с заданным числом случайных элементов, все они находятся в пределах заданного диапазона.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| rect | Extent | Указанная область (см. [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Параметры создания линий (см. [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Возвращаемое значение

Массив линий (см. перечисление [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentOutOfRangeException | Количество линий должно быть больше одного. |
| NullReferenceException | Extent должен иметь значение (не быть NULL) |

### См. также

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)


