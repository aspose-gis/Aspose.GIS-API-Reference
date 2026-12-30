---
title: "VectorLayer.UseAttributesIndex"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. WhereGreater gibi filtre yöntemlerinde öznitelik değerine göre filtrelemeyi hızlandırmak için öznitelik indeksini yükler. İndeks yoksa önce oluşturur. İndeksi yeniden oluşturmak için forceRebuild kullanın."
type: docs
weight: 200
url: /tr/net/aspose.gis/vectorlayer/useattributesindex/
---
## UseAttributesIndex(string, string, bool) {#useattributesindex_1}

Öznitelik indeksini yükler, böylece [`WhereGreater`](../../featuressequence/wheregreater/) gibi filtre yöntemlerinde öznitelik değerlerine göre filtrelemeyi hızlandırır. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz.

```csharp
public void UseAttributesIndex(string indexPath, string attributeName, bool forceRebuild = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indexPath | String | İndeks dosyasının yolu. |
| attributeName | String | İndeksin oluşturulacağı öznitelik adı. |
| forceRebuild | Boolean | İndeks zaten mevcut olsa bile yeniden oluşturulup oluşturulmayacağını belirler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Bu isimde bir öznitelik katmanda bulunamadı. |
| IOException | Bir G/Ç hatası oluştu. |
| InvalidOperationException | Belirtilen öznitelik için indeks bu katman için zaten yüklendi. |
| [GisException](../../gisexception/) | Dosya mevcut ancak Aspose.GIS tarafından oluşturulan bir öznitelik indeksi dosyası değil. |

### Ayrıca Bakınız

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseAttributesIndex(AbstractPath, string, bool) {#useattributesindex}

Öznitelik indeksini yükler, böylece [`WhereGreater`](../../featuressequence/wheregreater/) gibi filtre yöntemlerinde öznitelik değerlerine göre filtrelemeyi hızlandırır. İndeks mevcut değilse önce oluşturur. *forceRebuild* kullanarak indeksi yeniden oluşturmayı zorlayabilirsiniz.

```csharp
public virtual void UseAttributesIndex(AbstractPath indexPath, string attributeName, 
    bool forceRebuild = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indexPath | AbstractPath | İndeks dosyasının yolu. |
| attributeName | String | İndeksin oluşturulacağı öznitelik adı. |
| forceRebuild | Boolean | İndeks zaten mevcut olsa bile yeniden oluşturulup oluşturulmayacağını belirler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | Bu isimde bir öznitelik katmanda bulunamadı. |
| IOException | Bir G/Ç hatası oluştu. |
| InvalidOperationException | Belirtilen öznitelik için indeks bu katman için zaten yüklendi. |
| [GisException](../../gisexception/) | Dosya mevcut ancak Aspose.GIS tarafından oluşturulan bir öznitelik indeksi dosyası değil. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


