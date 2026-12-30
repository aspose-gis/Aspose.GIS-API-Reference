---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Dataset yöntemi. Belirtilen indeksteki katmanı okuma için açar"
type: docs
weight: 140
url: /tr/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Belirtilen indeksteki katmanı okuma için açar.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | Int32 | Açılacak katmanın indeksi. |
| seçenekler | DriverOptions | Açma seçenekleri. |

### Dönüş Değeri

Okuma için açılan katman.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentException | Options nesnesi bu veri kümesi için hatalı bir türe sahip. |
| ArgumentOutOfRangeException | İndeks aralık dışında |
| ArgumentException | Options nesnesi bu veri kümesi için hatalı bir türe sahip. |
| [GisException](../../gisexception/) | Katmandan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


