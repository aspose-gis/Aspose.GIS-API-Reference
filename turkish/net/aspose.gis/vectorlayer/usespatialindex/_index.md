---
title: "VectorLayer.UseSpatialIndex"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. WhereIntersects ve NearestTo gibi filtre yöntemlerinde öznitelik değerine göre filtrelemeyi hızlandırmak için uzamsal indeksi yükler. İndeks mevcut değilse önce oluşturur. İndeksi yeniden oluşturmak için forceRebuild kullanın."
type: docs
weight: 210
url: /tr/net/aspose.gis/vectorlayer/usespatialindex/
---
## UseSpatialIndex(string, bool) {#usespatialindex_1}

Öznitelik değerine göre filtreleme işlemlerini hızlandırmak için uzamsal indeksi yükler; örneğin [`WhereIntersects`](../../featuressequence/whereintersects/) ve [`NearestTo`](../nearestto/) yöntemlerinde. İndeks mevcut değilse önce oluşturur. İndeksi yeniden oluşturmak için *forceRebuild* kullanın.

```csharp
public void UseSpatialIndex(string indexPath, bool forceRebuild = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indexPath | String | İndeks dosyasının yolu. |
| forceRebuild | Boolean | İndeks zaten mevcut olsa bile yeniden oluşturulup oluşturulmayacağını belirler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| InvalidOperationException | Bu katman için uzamsal indeks zaten yüklü. |
| [GisException](../../gisexception/) | Dosya mevcut ancak Aspose.GIS tarafından oluşturulan bir uzamsal indeks dosyası değil. |

### Ayrıca Bakınız

* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## UseSpatialIndex(AbstractPath, bool) {#usespatialindex}

Öznitelik değerine göre filtreleme işlemlerini hızlandırmak için uzamsal indeksi yükler; örneğin [`WhereIntersects`](../../featuressequence/whereintersects/) ve [`NearestTo`](../nearestto/) yöntemlerinde. İndeks mevcut değilse önce oluşturur. İndeksi yeniden oluşturmak için *forceRebuild* kullanın.

```csharp
public virtual void UseSpatialIndex(AbstractPath indexPath, bool forceRebuild = false)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indexPath | AbstractPath | İndeks dosyasının yolu. |
| forceRebuild | Boolean | İndeks zaten mevcut olsa bile yeniden oluşturulup oluşturulmayacağını belirler. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Yol `null`. |
| IOException | Bir G/Ç hatası oluştu. |
| InvalidOperationException | Bu katman için uzamsal indeks zaten yüklü. |
| [GisException](../../gisexception/) | Dosya mevcut ancak Aspose.GIS tarafından oluşturulan bir uzamsal indeks dosyası değil. |

### Ayrıca Bakınız

* class [AbstractPath](../../abstractpath/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


