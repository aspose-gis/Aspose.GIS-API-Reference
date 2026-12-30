---
title: "Feature.GetValue"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Bir öznitelik değerini alır"
type: docs
weight: 30
url: /tr/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Bir öznitelik değerini alır.

```csharp
public object GetValue(string attributeName)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| attributeName | String | Öznitelik adı. |

### Dönüş Değeri

Özelliğin değeri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik adı `null`. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidOperationException | Bu öznitelik için değer bu özellikte ayarlanmamış. |

## Açıklamalar

Katman, katman için tanımlanan tüm öznitelikler için özelliklerinin değerler içermesini zorunlu kılmıyorsa, eksik bir değer istendiğinde bu yöntem InvalidOperationException hatasıyla başarısız olabilir. Böyle katmanlarla çalışırken [`GetValueOrDefault`](../getvalueordefault/) kullanmayı düşünün.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Bir öznitelik değerini alır.

```csharp
public T GetValue<T>(string attributeName)
```

| Parametre | Açıklama |
| --- | --- |
| T | Değer için istenen tür. |
| attributeName | Öznitelik adı. |

### Dönüş Değeri

Özelliğin değeri.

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

Bu yöntem, değeri otomatik olarak jenerik tip parametresinde istenen türe dönüştürür. Katman, katman için tanımlanan tüm öznitelikler için özelliklerinin değerler içermesini zorunlu kılmıyorsa, eksik bir değer istendiğinde bu yöntem InvalidOperationException hatasıyla başarısız olabilir. Böyle katmanlarla çalışırken [`GetValueOrDefault`](../getvalueordefault/) kullanmayı düşünün.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


