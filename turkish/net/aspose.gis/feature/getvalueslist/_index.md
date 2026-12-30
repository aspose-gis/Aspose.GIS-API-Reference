---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Bir öznitelik dizisinin değerlerini liste olarak alır."
type: docs
weight: 70
url: /tr/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Öznitelik dizisinin değerlerini bir liste olarak alır.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parametre | Açıklama |
| --- | --- |
| T | Değerler için istenen tip. |
| attributeName | Öznitelik adı. |
| separator | Dizinin öznitelik adı ile indeks değerini ayırmak için kullanılan bir dize. |
| count | Döndürülecek değerlerin sayısı (eksik değerler null olarak doldurulur) |

### Dönüş Değeri

Dizi indeks değerine göre farklı isimlere sahip özniteliklerin değer listesi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik adı `null`. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidOperationException | Bu öznitelik için değer bu özellikte ayarlanmamış. |
| InvalidCastException | Talep edilen tip IConvertible arayüzünü uygulamıyor. |
| InvalidCastException | Öznitelik değeri `null`, ancak talep edilen tip bir değer tipidir. |
| FormatException | Değer hatalı formatta olduğu için dönüşüm başarısız oldu. |
| OverflowException | Taşma nedeniyle dönüşüm başarısız oldu. |

## Açıklamalar

Bu, tek bir değer almak için [`GetValue`](../getvalue/) yöntemini kullanır. Böylece bu yöntem, değeri otomatik olarak genel tip parametresinde talep edilen tipe dönüştürür. Eğer indeks 0'da bir öznitelik bulunamazsa ArgumentException oluşturur.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


