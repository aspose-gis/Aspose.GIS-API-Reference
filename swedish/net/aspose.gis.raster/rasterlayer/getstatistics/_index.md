---
title: "RasterLayer.GetStatistics"
second_title: "Aspose.GIS för .NET API-referens"
description: "RasterLayer-metod. Beräkna sammanfattande statistik bestående av antal, summa, medel, min, max"
type: docs
weight: 160
url: /sv/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

Beräkna sammanfattande statistik bestående av antal, summa, medelvärde, min, max.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| bandIndex | Int32 | Indexet för bandet. Numreringen börjar från 0. |
| excludeNodataValue | Boolean | Tillåter att exkludera 'nodata'-värden. Om 'excludeNodataValue' är satt till false, betraktas alla pixlar. |

### Returvärde

Sammanfattande statistik.

### Se även

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


