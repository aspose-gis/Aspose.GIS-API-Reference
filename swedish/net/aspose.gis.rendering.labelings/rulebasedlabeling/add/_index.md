---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS för .NET API-referens"
description: "RuleBasedLabeling-metod. Lägger till en ny LabelingRule"
type: docs
weight: 40
url: /sv/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Lägger till en ny [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filter | Func`2 | Bestämmer när märkning ska tillämpas på ett objekt. |
| märkning | Märkning | Märkning som ska tillämpas på ett objekt när *filter* returnerar true. |

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Lägger till en regel.

```csharp
public void Add(LabelingRule rule)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| regel | LabelingRule | Regel att lägga till. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


