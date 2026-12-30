---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS för .NET API-referens"
description: "RasterLayer-metod. Warp rasterlagret till ett annat"
type: docs
weight: 210
url: /sv/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Transformerar rasterlagret till ett annat.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| alternativ | WarpOptions | Alternativ för reprojektionproceduren. |

### Returvärde

Warp-rasterlagret.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet får inte vara null. Parameternamn: options. |
| ArgumentException | Okänt källrumsligt referenssystem. |
| InvalidOperationException | Ursprungslagret får inte vara en annan WarpRasterLayer. |

### Se även

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


