---
title: "Dataset.EditLayerAt"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Belirtilen adla katmanı düzenleme için açar"
type: docs
weight: 100
url: /tr/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Belirtilen adla katmanı düzenleme için açar.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | Int32 | Düzenlenecek katmanın indeksi. |
| seçenekler | DriverOptions | Açma seçenekleri. |
| spatialReferenceSystem | SpatialReferenceSystem | Yeni geometriler için uzamsal referans sistemi. |

### Dönüş Değeri

Düzenleme için açılan katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Belirtilen ada sahip katman mevcut değil; Options nesnesi bu veri kümesi için hatalı bir türe sahip. |
| ArgumentException | Options nesnesi bu veri kümesi için hatalı bir türe sahip. |
| ArgumentNullException | İsim `null`. |
| [GisException](../../gisexception/) | Katmandan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


