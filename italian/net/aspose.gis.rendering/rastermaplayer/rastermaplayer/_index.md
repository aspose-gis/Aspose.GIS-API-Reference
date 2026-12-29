---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Costruttore RasterMapLayer. Crea una nuova istanza"
type: docs
weight: 10
url: /it/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Crea una nuova istanza.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | RasterLayer | Layer raster. |
| colorizer | RasterColorizer | Symbolizer da utilizzare per renderizzare il livello. Se `null`, verrà usato il colorizzatore predefinito. |
| keepOpen | Boolean | `true` per lasciare il livello aperto dopo che l'oggetto [`VectorMapLayer`](../../vectormaplayer/) è stato eliminato; altrimenti, `false`. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il livello è `null`. |

### Vedi anche

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


