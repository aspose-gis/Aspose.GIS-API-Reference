---
title: "RasterLayer.Crop"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RasterLayer yöntemi. Şekil formu ve bant maskesi kullanarak raster katmanını kırpar"
type: docs
weight: 110
url: /tr/net/aspose.gis.raster/rasterlayer/crop/
---
## Crop(IGeometry, double[]) {#crop}

Raster katmanını bir şekil formu (ve bant maskesi) kullanarak kırpar.

```csharp
public RasterLayer Crop(IGeometry geometry, double[] masks = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geometri | IGeometry | Geometri, şekil formunu temsil eder. |
| maskeler | Double[] | Kırpma katmanı için maske |

### Dönüş Değeri

Kırpılmış raster katmanı. Kesişim bulunamazsa `null` döndürür.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman null olamaz. Parametre adı: geometry. |
| NotSupportedException | Argüman çokgen veya yüzeyden farklı olamaz. Parametre adı: geometry. |
| InvalidOperationException | Orijinal katman başka bir CropRasterLayer olamaz. |
| [GisException](../../../aspose.gis/gisexception/) | Katmanı kırpma sırasında hata oluştu. |

### Ayrıca Bakınız

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)

---

## Crop(double[]) {#crop_1}

Raster katmanını bir bant maskesi kullanarak kırpar).

```csharp
public RasterLayer Crop(double[] masks)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| maskeler | Double[] | Kırpma katmanı için maske |

### Dönüş Değeri

Kırpılmış raster katmanı. Kesişim bulunamazsa `null` döndürür.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException |  |

### Ayrıca Bakınız

* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


