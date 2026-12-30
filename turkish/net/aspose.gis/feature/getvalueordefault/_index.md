---
title: "Feature.GetValueOrDefault"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Bir özelliğin değerini alır veya değer ayarlanmamış ya da null ise DefaultValue döndürür."
type: docs
weight: 40
url: /tr/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Bir özelliğin değerini alır, veya değer ayarlanmamış ya da `null` ise [`DefaultValue`](../../featureattribute/defaultvalue/) döndürür.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Bu yöntem, değeri otomatik olarak jenerik tip parametresinde istenen türe dönüştürür.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Bir özelliğin değerini alır, veya değer ayarlanmamış ya da `null` ise [`DefaultValue`](../../featureattribute/defaultvalue/) döndürür.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| attributeName | String | Öznitelik adı. |
| defaultValue | Object | Özellik değeri eksikse döndürülecek değer. Varsayılan değer `null`dır. |

### Dönüş Değeri

Özelliğin değeri.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Öznitelik adı `null`. |
| ArgumentException | Bu isimdeki öznitelik bu katmanda mevcut değil. |
| InvalidOperationException | Öznitelik kilitli değil. |
| InvalidOperationException | Bu öznitelik için değer bu özellikte ayarlanmamış. |

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Bir özelliğin değerini alır, veya değer ayarlanmamış ya da `null` ise [`DefaultValue`](../../featureattribute/defaultvalue/) döndürür.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parametre | Açıklama |
| --- | --- |
| T | Değer için istenen tür. |
| attributeName | Öznitelik adı. |
| defaultValue | Özellik değeri eksikse döndürülecek değer. |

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

Bu yöntem, değeri otomatik olarak jenerik tip parametresinde istenen türe dönüştürür.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


