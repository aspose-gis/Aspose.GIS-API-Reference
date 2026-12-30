---
title: "NumericFormat.General"
second_title: "Aspose.GIS for .NET API Referansı"
description: "NumericFormat yöntemi. Sayıyı, sayının tipine ve bir hassasiyet belirteci bulunup bulunmadığına bağlı olarak sabit nokta veya bilimsel gösterimden daha kompakt olana dönüştürür. Kullanılması önerilir."
type: docs
weight: 30
url: /tr/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Bir sayıyı, sayının türüne ve bir hassasiyet belirteci olup olmamasına bağlı olarak sabit noktalı veya bilimsel gösterimden daha kompakt olana dönüştürür. Kullanılması önerilir.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| hassasiyet | Int32 | Hassasiyet, sonuç dizgesinde görünebilecek azami anlamlı basamak sayısını tanımlar. Hassasiyet sıfır ise "15" değeri kullanılır. Kullanılabilir azami hassasiyet "17"'dir. |

### Dönüş Değeri

Genel Biçim Belirteci.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Anlamlı basamak sayısı 0'dan küçük veya 17'den büyük. |

## Açıklamalar

Kod dahili olarak WKT için sayı dizelerini şu şekilde oluşturuyor: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Ayrıca Bakınız

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)


