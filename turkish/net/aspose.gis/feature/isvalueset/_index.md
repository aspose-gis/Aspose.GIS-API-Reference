---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Öznitelik değerinin bu özellikte ayarlanıp ayarlanmadığını kontrol eder."
type: docs
weight: 90
url: /tr/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Bu özellikte öznitelik değerinin ayarlanıp ayarlanmadığını kontrol eder.

```csharp
public bool IsValueSet(string attributeName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| attributeName | String | Öznitelik adı. |

### Dönüş Değeri

`true` eğer belirtilen öznitelik için değer ayarlanmışsa; aksi takdirde `false`.

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Öznitelik kilitli değil. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| ArgumentNullException | Öznitelik adı `null`. |

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


