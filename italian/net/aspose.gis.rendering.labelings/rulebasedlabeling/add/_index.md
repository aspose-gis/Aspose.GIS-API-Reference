---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "RuleBasedLabeling method. Aggiunge un nuovo LabelingRule"
type: docs
weight: 40
url: /it/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Aggiunge un nuovo [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filtro | Func`2 | Determina quando l'etichettatura dovrebbe essere applicata a una feature. |
| etichettatura | Etichettatura | Etichettatura da applicare a una feature quando *filter* restituisce true. |

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Aggiunge una regola.

```csharp
public void Add(LabelingRule rule)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| regola | LabelingRule | Regola da aggiungere. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


