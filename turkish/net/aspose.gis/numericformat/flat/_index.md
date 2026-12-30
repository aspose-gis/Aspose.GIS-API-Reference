---
title: "NumericFormat.Flat"
second_title: "Aspose.GIS for .NET API Referansı"
description: "NumericFormat yöntemi. Bir sayıyı bilimsel gösterim olmadan sabit noktalı metne dönüştürür"
type: docs
weight: 20
url: /tr/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Bir sayıyı bilimsel gösterim olmadan sabit noktalı metne dönüştürür.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| anlamlıBasamaklar | Int32 | Anlamlı basamak sayısı. Kullanılabilir azami hassasiyet "308"'dir. |

### Dönüş Değeri

Yuvarlama Hassasiyet Belirteci.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Önemli basamak sayısı 0'dan küçük veya 308'den büyük. |

## Açıklamalar

İçeride kod, WKT için sayı dizgelerini şu şekilde üretiyor: coordinate.ToString(\"0.##..\", CultureInfo.InvariantCulture) kararı.

### Ayrıca Bakınız

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


