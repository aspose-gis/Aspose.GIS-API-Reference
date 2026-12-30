---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS for .NET API Referansı"
description: "FeaturesSequence yöntemi. Seçim kriterlerini linq kullanarak tek bir sorguya birleştirir"
type: docs
weight: 110
url: /tr/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Seçim kriterlerini linq kullanarak tek bir sorguya birleştirir.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filteringPredicate | Func`2 | Filtreleme için lambda işlevi. |

### Dönüş Değeri

Seçim koşullarını karşılayan öznitelik değerine sahip özellikler.

### İstisnalar

| istisna | koşul |
| --- | --- |
| NullReferenceException | Temel dizi `null` ise veya koşul `null` ise. |

### Ayrıca Bakınız

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


