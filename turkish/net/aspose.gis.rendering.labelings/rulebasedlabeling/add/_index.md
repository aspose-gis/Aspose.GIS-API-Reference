---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS for .NET API Referansı"
description: "RuleBasedLabeling yöntemi. Yeni bir LabelingRule ekler"
type: docs
weight: 40
url: /tr/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Yeni bir [`LabelingRule`](../../labelingrule/) ekler.

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| filtre | Func`2 | Etiketlemenin bir özelliğe ne zaman uygulanacağını belirler. |
| etiketleme | Etiketleme | *filter* true döndürdüğünde bir özelliğe uygulanacak etiketleme. |

### Ayrıca Bakınız

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Bir kural ekler.

```csharp
public void Add(LabelingRule rule)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kural | LabelingRule | Eklenecek kural. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |

### Ayrıca Bakınız

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


