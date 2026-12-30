---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "EsriAsciiDriver yöntemi. Katmanı okuma için açar"
type: docs
weight: 20
url: /tr/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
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
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Bir katmanı okuma için açar.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | String | Dosyanın yolu. |
| seçenekler | EsriAsciiOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Bir katmanı okuma için açar.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | EsriAsciiOptions | Sürücüye özgü seçenekler. |

### Dönüş Değeri

Bir [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) örneği.

### Ayrıca Bakınız

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


