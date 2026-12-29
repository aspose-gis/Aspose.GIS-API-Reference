---
title: "RasterMapLayer.RasterMapLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RasterMapLayer-Konstruktor. Erstellt eine neue Instanz"
type: docs
weight: 10
url: /de/net/aspose.gis.rendering/rastermaplayer/rastermaplayer/
---
## RasterMapLayer constructor

Erstellt eine neue Instanz.

```csharp
public RasterMapLayer(RasterLayer layer, RasterColorizer colorizer = null, bool keepOpen = false)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | RasterLayer | Raster-Layer. |
| colorizer | RasterColorizer | Symbolizer, der zum Rendern der Ebene verwendet wird. Wenn `null`, wird der Standard-Colorizer verwendet. |
| keepOpen | Boolean | `true`, um die Ebene nach der Entsorgung des [`VectorMapLayer`](../../vectormaplayer/)‑Objekts geöffnet zu lassen; andernfalls `false`. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Ebene ist `null`. |

### Siehe auch

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterColorizer](../../../aspose.gis.rendering.colorizers/rastercolorizer/)
* class [RasterMapLayer](../)
* namespace [Aspose.Gis.Rendering](../../rastermaplayer/)
* assembly [Aspose.GIS](../../../)


