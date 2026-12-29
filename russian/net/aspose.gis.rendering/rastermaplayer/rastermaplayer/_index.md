---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Конструктор RasterMapLayer. Создаёт новый экземпляр"
type: docs
weight: 10
url: /ru/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Создаёт новый экземпляр.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | RasterLayer | Растровый слой. |
| colorizer | RasterColorizer | Символизатор, используемый для рендеринга слоя. Если `null`, будет использован colorizer по умолчанию. |
| keepOpen | Boolean | `true` — оставлять слой открытым после того, как объект [`VectorMapLayer`](../../vectormaplayer/) будет освобождён; иначе — `false`. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Слой равен `null`. |

### См. также

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


