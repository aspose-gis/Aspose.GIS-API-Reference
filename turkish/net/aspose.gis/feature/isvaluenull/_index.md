---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Belirtilen öznitelğin açıkça null değerine ayarlanıp ayarlanmadığını belirler."
type: docs
weight: 80
url: /tr/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Belirtilen öznitelik açıkça `null` değerine ayarlanıp ayarlanmadığını belirler.

```csharp
public bool IsValueNull(string attributeName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| attributeName | String | Öznitelik adı. |

### Dönüş Değeri

`true` eğer öznitelik değeri `null` ise; aksi takdirde `false`.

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


