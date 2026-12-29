---
title: "RasterLayer.GetBand"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RasterLayer. Возвращает полосу по указанному индексу"
type: docs
weight: 130
url: /ru/net/aspose.gis.raster/rasterlayer/getband/
---
## RasterLayer.GetBand method

Получает канал по указанному индексу.

```csharp
public abstract IRasterBand GetBand(int index = 0)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | Int32 | Номера полос начинаются с 0, и если полоса не указана, считается, что она равна 0. |

### Возвращаемое значение

Возвращает базовые метаданные о растровой полосе.

## Примечания

Если растр не содержит полос, генерируется ошибка.

### См. также

* interface [IRasterBand](../../irasterband/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


