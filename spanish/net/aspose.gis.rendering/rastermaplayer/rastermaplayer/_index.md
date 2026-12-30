---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Constructor de RasterMapLayer. Crea una nueva instancia"
type: docs
weight: 10
url: /es/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Crea una nueva instancia.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | RasterLayer | Capa ráster. |
| colorizer | RasterColorizer | Symbolizer a usar para renderizar la capa. Si `null`, se usará el colorizador predeterminado. |
| keepOpen | Boolean | `true` para dejar la capa abierta después de que el objeto [`VectorMapLayer`](../../vectormaplayer/) sea eliminado; de lo contrario, `false`. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La capa es `null`. |

### Ver también

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


