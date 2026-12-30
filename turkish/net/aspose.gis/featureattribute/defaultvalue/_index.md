---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FeatureAttribute özelliği. Eksik veriyi gösteren bir değeri alır veya ayarlar"
type: docs
weight: 50
url: /tr/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Eksik veriyi gösteren bir değeri öznitelik için alır veya ayarlar.

```csharp
public object DefaultValue { get; set; }
```

### İstisnalar

| istisna | koşul |
| --- | --- |
| InvalidOperationException | Öznitelik kilitlidir. |
| InvalidOperationException | Öznitelik `null` değerlerine izin vermez. |

## Açıklamalar

Bu, bir öznitelik `null` değerine izin vermediğinde eksik bir bilgi parçasını temsil eden değerdir. `null` değerlerine izin veren öznitelikler için ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` açıkça değiştirilmediği sürece `null` olur.

### Ayrıca Bakınız

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


