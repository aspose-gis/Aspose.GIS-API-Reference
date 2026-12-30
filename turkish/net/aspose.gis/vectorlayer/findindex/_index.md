---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer yöntemi. Koşula göre bir Özellik indeksini arıyor"
type: docs
weight: 140
url: /tr/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Koşula göre bir [`Feature`](../../feature/) indeksini arıyor.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| eşleşme | Func`2 | Arama için koşul. |

### Dönüş Değeri

Eğer bulunursa, *match* tarafından tanımlanan koşulları karşılayan bir [`Feature`](../../feature/) öğesinin ilk görülüşünün sıfır tabanlı indeksi; aksi takdirde -1.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Eğer koşul null ise. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


