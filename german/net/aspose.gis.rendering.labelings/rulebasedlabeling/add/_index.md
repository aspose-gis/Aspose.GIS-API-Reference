---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "RuleBasedLabeling-Methode. Fügt ein neues LabelingRule hinzu."
type: docs
weight: 40
url: /de/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Fügt ein neues [`LabelingRule`](../../labelingrule/) hinzu.

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Filter | Func`2 | Bestimmt, wann das Labeling auf ein Feature angewendet werden soll. |
| Kennzeichnung | Kennzeichnung | Kennzeichnung, die auf ein Feature angewendet wird, wenn *filter* true zurückgibt. |

### Siehe auch

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Fügt eine Regel hinzu.

```csharp
public void Add(LabelingRule rule)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Regel | LabelingRule | Regel zum Hinzufügen. |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Argument ist `null`. |

### Siehe auch

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


