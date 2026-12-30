---
title: "VectorLayer.Item"
second_title: "Aspose.GIS for .NET API Referansı"
description: "VectorLayer özelliği. Belirtilen indeksteki Feature'ı alır."
type: docs
weight: 70
url: /tr/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Belirtilen indeksteki [`Feature`](../../feature/) alır.

```csharp
public virtual Feature this[int index] { get; }
```

| Parametre | Açıklama |
| --- | --- |
| indeks | Özelliğin indeksi. |

### Property Value

Bu [`Feature`](../../feature/).

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Katman yalnızca yazma olarak açılırsa fırlatılır. |
| ArgumentOutOfRangeException | İndeks aralık dışında. |
| [GisException](../../gisexception/) | Dosyadan özelliği okurken hata oluştu. |
| IOException | Bir G/Ç hatası oluştu. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


