---
title: "Feature.SetValues"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Tüm özellikler için yeni değerler ayarlar. Ayrıca tek bir çağrıda değer ayarlamayı kolaylaştırmak için CopyValues yöntemini kullanmayı düşünün."
type: docs
weight: 120
url: /tr/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Tüm özellikler için yeni değerler ayarlar. Ayrıca tek bir çağrıda değer ayarlamayı kolaylaştırmak için [`CopyValues`](../copyvalues/) yöntemini kullanmayı düşünün.

```csharp
public int SetValues(object[] values)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değerler | Object[] | Yeni değerlerin dizisi. |

### Dönüş Değeri

Ayarlanan özellik değeri sayısı.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null` olamaz. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidCastException | Değerin türü IConvertible arayüzünü uygulamıyor. |
| FormatException | Değer hatalı formatta olduğu için dönüşüm başarısız oldu. |
| OverflowException | Taşma nedeniyle dönüşüm başarısız oldu. |

## Açıklamalar

Bu yöntem, her bir değeri otomatik olarak özelliğin türüne dönüştürür. Değerler dizisinin uzunluğunun özellik sayısıyla eşleşmesi gerekmez. Dizi uzunluğu özellik sayısından büyükse, dizi değerlerinin tümü özelliklere kopyalanır; daha küçükse, yalnızca dizi uzunluğu kadar değer özelliklere, sıralama 0 olan özellik değerinden başlayarak kopyalanır.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


