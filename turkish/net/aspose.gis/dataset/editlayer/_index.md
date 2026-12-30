---
title: "Dataset.EditLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Belirtilen adla katmanı düzenleme için açar"
type: docs
weight: 90
url: /tr/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

Belirtilen adla katmanı düzenleme için açar.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Düzenlenecek katmanın adı. |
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


