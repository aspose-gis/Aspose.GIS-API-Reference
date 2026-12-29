---
title: "RasterLayer.GetStatistics"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RasterLayer. Вычисляет сводную статистику, включающую количество, сумму, среднее, минимум, максимум."
type: docs
weight: 160
url: /ru/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

Вычисляет сводную статистику, включающую количество, сумму, среднее, минимум, максимум.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| bandIndex | Int32 | Индекс полосы. Нумерация начинается с 0. |
| excludeNodataValue | Булево | Позволяет исключать значения 'nodata'. Если 'excludeNodataValue' установлено в false, то учитываются все пиксели. |

### Возвращаемое значение

Сводная статистика.

### См. также

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


