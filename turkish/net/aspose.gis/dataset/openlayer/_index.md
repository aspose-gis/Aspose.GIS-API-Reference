---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Belirtilen adla katmanı okuma için açar"
type: docs
weight: 130
url: /tr/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Belirtilen adla katmanı okuma için açar.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ad | String | Açılacak katmanın adı. |
| seçenekler | DriverOptions | Açma seçenekleri. |

### Dönüş Değeri

Okuma için açılan katman.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


