---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RasterDriver yöntemi. Katmanı okuma için açar"
type: docs
weight: 20
url: /tr/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Katmanı okumak için açar.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Katmanı okumak için açar.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü raster katmanlarını açamaz (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Katmanı okumak için açar.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| NotSupportedException | Sürücü raster katmanlarını açamaz (bkz. [`CanOpenLayers`](../canopenlayers/)). |

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Katmanı okumak için açar.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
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
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


