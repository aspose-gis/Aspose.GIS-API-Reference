---
title: "Classe RuleBasedLabeling"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Labelings.RuleBasedLabeling. Applica un'etichettatura alla feature secondo regole definite dall'utente"
type: docs
weight: 4140
url: /it/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

Applica un'etichettatura alla feature secondo regole definite dall'utente.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | Ottiene il numero di regole. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | Ottiene la regola all'indice specificato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | Aggiunge una regola. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | Aggiunge un nuovo [`LabelingRule`](../labelingrule/). |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | Aggiunge un'etichettatura che verrà applicata alle feature che non corrispondono a nessuna regola di filtraggio. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | Restituisce un enumeratore che itera attraverso le regole. |

### Vedi anche

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


