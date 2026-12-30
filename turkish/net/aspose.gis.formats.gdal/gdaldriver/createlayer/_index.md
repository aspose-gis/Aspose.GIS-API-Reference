---
title: "GdalDriver.CreateLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "GdalDriver yöntemi. Bir katman oluşturur ve yeni özellikler eklemek için açar"
type: docs
weight: 40
url: /tr/net/aspose.gis.formats.gdal/gdaldriver/createlayer/
---
## GdalDriver.CreateLayer method

Bir katman oluşturur ve yeni öznitelikler eklemek için açar.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| yol | AbstractPath | Dosyanın yolu. |
| seçenekler | DriverOptions | Sürücüye özgü seçenekler. |
| spatialReferenceSystem | SpatialReferenceSystem | Uzamsal referans sistemi. |

### Dönüş Değeri

Bir [`VectorLayer`](../../../aspose.gis/vectorlayer/) örneği.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman zaten mevcut. |
| NotSupportedException | Uzamsal referans sistemi sürücü tarafından desteklenmiyor. |

### Ayrıca Bakınız

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [GdalDriver](../)
* namespace [Aspose.Gis.Formats.GDAL](../../gdaldriver/)
* assembly [Aspose.GIS](../../../)


