---
title: "RuleBasedLabeling.Add"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RuleBasedLabeling. Ajoute un nouveau LabelingRule"
type: docs
weight: 40
url: /fr/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Ajoute un nouveau [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filter | Func`2 | Détermine quand l'étiquetage doit être appliqué à une entité. |
| labeling | Labeling | Étiquetage à appliquer à une entité lorsque *filter* renvoie true. |

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Ajoute une règle.

```csharp
public void Add(LabelingRule rule)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| règle | LabelingRule | Règle à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


