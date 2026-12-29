---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RasterLayer-Methode. Verzerrt die Rasterebene zu einer anderen"
type: docs
weight: 210
url: /de/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Verformt das Raster-Layer zu einem anderen.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Optionen | WarpOptions | Optionen für das Reprojektionsverfahren. |

### Rückgabewert

Die verzerrte Rasterebene.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument darf nicht null sein. Parametername: options. |
| ArgumentException | Unbekanntes räumliches Referenzsystem der Quelle. |
| InvalidOperationException | Ursprüngliche Ebene darf nicht ein anderer WarpRasterLayer sein. |

### Siehe auch

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


