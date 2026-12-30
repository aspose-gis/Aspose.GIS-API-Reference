---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FeatureAttributeCollection özelliği. Belirtilen indeksteki FeatureAttribute'ı alır veya ayarlar"
type: docs
weight: 30
url: /tr/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Belirtilen indeksteki [`FeatureAttribute`](../../featureattribute/) alır veya ayarlar.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parametre | Açıklama |
| --- | --- |
| indeks | Alınacak veya ayarlanacak özniteliğin sıfır tabanlı indeksi. |

### Dönüş Değeri

Belirtilen indeksteki öznitelik.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | İndeks aralık dışında. |
| InvalidOperationException | Kilitli bir koleksiyonu değiştirmeye çalışma. |

### Ayrıca Bakınız

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Belirtilen adla [`FeatureAttribute`](../../featureattribute/) alır veya ayarlar.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parametre | Açıklama |
| --- | --- |
| ad | Özniteliklerin adı. |

### Dönüş Değeri

Belirtilen ada sahip öznitelik, bulunamazsa `null`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik adı `null`. |

### Ayrıca Bakınız

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


