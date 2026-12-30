---
title: "PrecisionModel.Rounding"
second_title: "Aspose.GIS for .NET API Referansı"
description: "PrecisionModel yöntemi. Yuvarlama hassasiyet modelini döndürür. Yuvarlama hassasiyet modeline göre yalnızca sınırlı sayıda basamak anlamlıdır."
type: docs
weight: 20
url: /tr/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Yuvarlama hassasiyet modeli döndürür. Yuvarlama hassasiyet modeline göre yalnızca sınırlı sayıda basamak anlamlıdır.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| anlamlıBasamaklar | Int32 | Anlamlı basamak sayısı. |

### Dönüş Değeri

Yuvarlama Hassasiyet modeli.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentOutOfRangeException | Anlamlı basamak sayısı 0'dan küçük veya 15'ten büyük. |

## Açıklamalar

Bir koordinata uygulandığında, aşağıdaki kod hassasiyeti azaltmak için kullanılır:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Ayrıca Bakınız

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)


