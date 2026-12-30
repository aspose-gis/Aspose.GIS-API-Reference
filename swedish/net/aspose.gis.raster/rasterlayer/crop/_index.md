---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS för .NET API-referens"
description: "RasterLayer-metod. Beskär rasterlagret med en form och bandmask"
type: docs
weight: 110
url: /sv/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Beskär rasterlagret med en form (och bandmask).

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| geometri | IGeometry | Geometri representerade formen. |
| masker | Double[] | Mask för beskärningslager |

### Returvärde

Det beskurna rasterlagret. Om inga korsningar hittas returneras `null`.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet får inte vara null. Parameternamn: geometry. |
| NotSupportedException | Argumentet får inte vara annorlunda än polygon eller yta. Parameternamn: geometry. |
| InvalidOperationException | Ursprungslagret får inte vara en annan CropRasterLayer. |
| [GisException](../../../aspose.gis/gisexception/) | Fel vid beskärning av lagret. |

### Se även

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Beskär rasterlagret med en bandmask).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| masker | Double[] | Mask för beskärningslager |

### Returvärde

Det beskurna rasterlagret. Om inga korsningar hittas returneras `null`.

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException |  |

### Se även

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


