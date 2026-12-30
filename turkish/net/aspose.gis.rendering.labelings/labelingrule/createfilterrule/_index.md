---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS for .NET API Referansı"
description: "LabelingRule yöntemi. Filtreyi geçtiğinde özelliğe etiket uygulayan yeni bir kural oluşturur."
type: docs
weight: 20
url: /tr/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Filtreyi geçtiğinde özelliğe bir etiketleme uygulayan yeni bir kural oluşturur.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filtre | Func`2 | Etiketlemenin ne zaman kullanılacağını belirler. |
| etiketleme | Etiketleme | Uygulanacak etiketleme. |

### Dönüş Değeri

Yeni LabelingRule nesnesi.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Filtre `null`. |

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


