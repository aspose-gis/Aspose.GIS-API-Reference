---
title: "Feature.SetValue"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Bir öznitelik için yeni bir değer ayarlar."
type: docs
weight: 100
url: /tr/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Bir öznitelik için yeni bir değer ayarlar.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parametre | Açıklama |
| --- | --- |
| T | Değerin tipi. |
| attributeName | Öznitelik adı. |
| değer | Özelliğin değeri. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik adı `null`. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidCastException | Değerin türü IConvertible arayüzünü uygulamıyor. |
| FormatException | Değer hatalı formatta olduğu için dönüşüm başarısız oldu. |
| OverflowException | Taşma nedeniyle dönüşüm başarısız oldu. |

## Açıklamalar

Bu yöntem, değeri otomatik olarak özelliğin türüne dönüştürür.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


