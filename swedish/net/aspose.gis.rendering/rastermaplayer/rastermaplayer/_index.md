---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "RasterMapLayer-konstruktor. Skapar en ny instans"
type: docs
weight: 10
url: /sv/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Skapar ny instans.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | RasterLayer | Rasterlager. |
| färgsättare | RasterColorizer | Symbolizer att använda för att rendera lagret. Om `null` används standardfärgsättare. |
| keepOpen | Boolean | `true` för att lämna lagret öppet efter att [`VectorMapLayer`](../../vectormaplayer/)-objektet har frigjorts; annars `false`. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Lagret är `null`. |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


