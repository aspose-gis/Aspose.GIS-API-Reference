---
title: "NumericFormat Sınıfı"
type: docs
weight: 2870
url: /tr/python-net/aspose.gis/numericformat/
---

**Summary:** [NumericFormat](/psd/python-net/aspose.gis/numericformat/) are used to format common numeric types in text.

**Module:** [aspose.gis](/psd/python-net/aspose.gis/)

**Full Name:** aspose.gis.NumericFormat

**Aspose.PSD Version:** 25.9.0

## **Properties**
| **Name** | **Type** | **Access** | **Açıklama** |
| :- | :- | :- | :- |
| round_trip [static] | [NumericFormat](/psd/python-net/aspose.gis/numericformat) | r | Bir sayısal değerin bir dizeye dönüştürülmesini ve aynı sayısal değere geri ayrıştırılmasını sağlamaya çalışır.<br/>             |
## **Methods**
| **Name** | **Açıklama** |
| :- | :- |
| [flat(significant_digits)](#flat_significant_digits_1) | Bir sayıyı bilimsel gösterim olmadan sabit noktalı metne dönüştürür. |
| [general(precision)](#general_precision_2) | Bir sayıyı, sayının türüne ve bir hassasiyet belirteci olup olmamasına bağlı olarak, sabit noktalı veya bilimsel gösterimden daha kompakt olana dönüştürür.<br/>            Kullanılması önerilir. |


### Method: flat(significant_digits)  [static] {#flat_significant_digits_1}


```
 flat(significant_digits) 
```

Bir sayıyı bilimsel gösterim olmadan sabit noktalı metne dönüştürür.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| significant_digits | int | Anlamlı basamak sayısı. Kullanılabilir maksimum hassasiyet "308"dır. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Yuvarlama Hassasiyet Belirteci. |


### Method: general(precision)  [static] {#general_precision_2}


```
 general(precision) 
```

Bir sayıyı, sayının türüne ve bir hassasiyet belirteci olup olmamasına bağlı olarak, sabit noktalı veya bilimsel gösterimden daha kompakt olana dönüştürür.<br/>            Kullanılması önerilir.

**Parameters:**

| Parametre | Tür | Açıklama |
| :- | :- | :- |
| hassasiyet | int | Hassasiyet, sonuç dizesinde görünebilecek maksimum anlamlı basamak sayısını tanımlar.<br/>            Hassasiyet sıfır ise, "15" değeri kullanılır. Kullanılabilir maksimum hassasiyet "17"dir. |

**Returns**

| Tür | Açıklama |
| :- | :- |
| [NumericFormat](/psd/python-net/aspose.gis/numericformat) | Genel Biçim Belirteci. |


