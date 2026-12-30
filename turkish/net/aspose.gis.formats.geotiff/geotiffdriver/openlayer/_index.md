---
title: "GeoTiffDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GeoTiffDriver yöntemi. Katmanı okuma için açar"
type: docs
weight: 20
url: /tr/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Katmanı okumak için açar.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | RasterDriverOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Seçenekler nesnesi bu sürücü için hatalı bir türe sahip. |
| ArgumentNullException | Yol `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü raster katmanlarını açamaz (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

Bir katmanı okuma için açar.

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | GeoTiffOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

Bir katmanı okuma için açar.

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | GeoTiffOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


