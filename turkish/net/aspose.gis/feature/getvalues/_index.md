---
title: "Feature.GetValues"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Feature yöntemi. Tüm özniteliklerin değerlerini bir dizi içinde döndürür"
type: docs
weight: 50
url: /tr/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Tüm özniteliklerin değerlerini bir dizi olarak döndürür.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değerler | Object[] | Öznitelik değerlerinin kopyalanacağı dizi. |
| defaultValue | Object | Öznitelik değeri eksik (ayarlanmamış) ise döndürülecek değer. Varsayılan değer `null`'dır. 'unset' ve '`null`' değerlerini ayırmak için 'DBNull.Value' kullanılmasını düşünün. |

### Dönüş Değeri

Birçok öznitelik kopyalandı.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| InvalidOperationException | Öznitelik kilitli değil. |

## Açıklamalar

Özelliğin değer öznitelikleri, parametre olarak geçirilen değerler dizisine kopyalanır. Ayarlanmamış değere sahip öznitelikler için belirtilen 'unsetValue' parametresi döndürülür. Değerler dizisinin uzunluğunun, özellikteki öznitelik sayısıyla eşleşmesi gerekmez. Dizi uzunluğu öznitelik sayısından büyükse, tüm öznitelik değerleri diziye kopyalanır; daha küçükse, sadece dizi uzunluğu kadar öznitelik değeri, sıralama 0'dan başlayarak diziye kopyalanır.

### Ayrıca Bakınız

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


