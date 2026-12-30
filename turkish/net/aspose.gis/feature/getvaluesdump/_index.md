---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Tüm özniteliklerin değerlerini bir dizi içinde döndürür. Ek bellek tahsisinden kaçınmak için GetValues yöntemini kullanmayı düşünün."
type: docs
weight: 60
url: /tr/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Tüm özniteliklerin değerlerini bir dizi içinde döndürür. Ek bellek tahsisinden kaçınmak için [`GetValues`](../getvalues/) yöntemini kullanmayı düşünün.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| defaultValue | Object | Öznitelik değeri eksik (ayarlanmamış) ise döndürülecek değer. Varsayılan değer `null`'dır. 'unset' ve '`null`' değerlerini ayırmak için 'DBNull.Value' kullanılmasını düşünün. |

### Dönüş Değeri

Öznitelik değerlerini kopyalamak için yeni bir dizi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| InvalidOperationException | Öznitelik kilitli değil. |

## Açıklamalar

Özelliğin değer öznitelikleri, parametre olarak geçirilen değerler dizisine kopyalanır. Değeri ayarlanmamış öznitelikler için belirtilen 'unsetValue' parametresi döndürülür.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


