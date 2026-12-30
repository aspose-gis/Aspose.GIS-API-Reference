---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RasterLayer yöntemi. Raster katmanını başka birine dönüştürür"
type: docs
weight: 210
url: /tr/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Raster katmanını başka birine dönüştürür.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| seçenekler | WarpOptions | Yeniden projeksiyon prosedürü için seçenekler. |

### Dönüş Değeri

Bükülmüş raster katmanı.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null olamaz. Parametre adı: options. |
| ArgumentException | Bilinmeyen kaynak mekansal referans sistemi. |
| InvalidOperationException | Orijinal katman başka bir WarpRasterLayer olamaz. |

### Ayrıca Bakınız

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


