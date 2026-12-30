---
title: "Sınıf Metered"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Metered sınıfı. Ölçümlü anahtarı ayarlamak için yöntemler sağlar"
type: docs
weight: 3420
url: /tr/net/aspose.gis/metered/
---
## Metered class

Ölçülen anahtarı ayarlamak için yöntemler sağlar.

```csharp
public class Metered
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| static [GetConsumptionCredit](../../aspose.gis/metered/getconsumptioncredit/)() | Tüketim kredisini alır |
| static [GetConsumptionQuantity](../../aspose.gis/metered/getconsumptionquantity/)() | Tüketim dosya boyutunu alır |
| static [ResetMeteredKey](../../aspose.gis/metered/resetmeteredkey/)() | Önceden ayarlanmış lisansı kaldırır |
| static [SetMeteredKey](../../aspose.gis/metered/setmeteredkey/)(string, string) | Ölçümlü genel ve özel anahtarı ayarlar |

## Örnekler

Bu örnekte, ölçümlü genel ve özel anahtarı ayarlamaya çalışılacak

```csharp
[C#]

Metered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Metered.SetMeteredKey("PublicKey", "PrivateKey")
```

bileşen jar dosyası:

```csharp
Metered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ayrıca Bakınız

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


