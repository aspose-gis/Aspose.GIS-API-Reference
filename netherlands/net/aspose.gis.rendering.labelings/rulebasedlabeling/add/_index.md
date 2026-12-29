---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "RuleBasedLabeling-methode. Voegt een nieuwe LabelingRule toe"
type: docs
weight: 40
url: /nl/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Voegt een nieuwe [`LabelingRule`](../../labelingrule/) toe.

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filter | Func`2 | Bepaalt wanneer labeling moet worden toegepast op een feature. |
| labeling | Labeling | Labeling die moet worden toegepast op een feature wanneer *filter* `true` retourneert. |

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Voegt een regel toe.

```csharp
public void Add(LabelingRule rule)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| regel | LabelingRule | Regel om toe te voegen. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


