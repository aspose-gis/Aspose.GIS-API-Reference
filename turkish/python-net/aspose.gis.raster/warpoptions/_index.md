---
title: "WarpOptions Sınıfı"
type: docs
weight: 100
url: /tr/python-net/aspose.gis.raster/warpoptions/
---

**Summary:** Options for raster warping.

**Module:** [aspose.gis.raster](/psd/python-net/aspose.gis.raster/)

**Full Name:** aspose.gis.raster.WarpOptions

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **Açıklama** |
| :- | :- |
| [WarpOptions()](#WarpOptions__1) | WarpOptions sınıfının yeni bir örneğini başlatır |
## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| cell_height | double | r/w | Raster hücresinin yeni yüksekliğini (hedef coğrafi referans birimlerinde) belirtir.<br/>            Değer 0 olarak ayarlanırsa, [WarpOptions.cell_height](/psd/python-net/aspose.gis.raster/warpoptions/) otomatik olarak hesaplanır. Varsayılan değer "0". |
| cell_width | double | r/w | Raster hücresinin yeni genişliğini (hedef coğrafi referans birimlerinde) belirtir.<br/>            Değer 0 olarak ayarlanırsa, [WarpOptions.cell_width](/psd/python-net/aspose.gis.raster/warpoptions/) otomatik olarak hesaplanır. Varsayılan değer "0". |
| default_spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Eksikse kaynak mekansal referans için bir değer belirtir. |
| yükseklik | int | r/w | Çıktı raster yüksekliğini piksel ve sütun olarak belirtir.<br/>            Değer 0 olarak ayarlanırsa, yükseklik otomatik olarak hesaplanır. Varsayılan değer "0". |
| target_extent | [Extent](/psd/python-net/aspose.gis/extent) | r/w | Warp edilecek raster katmanının sınırlarını belirtir.<br/>            <see langword="null" /> olarak ayarlanırsa, uzama warp sırasında rasterdeki tüm hücreleri kapsayacak şekilde hesaplanır. |
| target_spatial_reference_system | [SpatialReferenceSystem](/psd/python-net/aspose.gis.spatialreferencing/spatialreferencesystem/) | r/w | Hedef mekansal referansı belirtir.<br/>            <see langword="null" /> olarak ayarlanırsa, varsayılan veya kaynak mekansal referans kullanılır. |
| width | int | r/w | Çıktı raster genişliğini piksel ve sütun olarak belirtir.<br/>            Değer 0 olarak ayarlanırsa, genişlik otomatik olarak hesaplanır. Varsayılan değer "0". |


### Constructor: WarpOptions() {#WarpOptions__1}


```
 WarpOptions() 
```

WarpOptions sınıfının yeni bir örneğini başlatır

