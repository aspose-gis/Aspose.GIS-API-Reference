---
title: "Classe LabelingRule"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Labelings.LabelingRule. Una regola definita dall'utente per RuleBasedLabeling"
type: docs
weight: 4080
url: /it/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Una regola definita dall'utente per [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Determina se "filter-rule" deve applicare l'etichettatura alla feature. Se restituisce `true` l'etichettatura viene usata; altrimenti la feature viene ignorata. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Restituisce un valore che indica se questa regola è "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Restituisce un valore che indica se questa regola è "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Etichettatura da applicare alla feature. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Crea una nuova regola che applica un'etichettatura alla feature ogni volta che non corrisponde a nessuna regola di filtro. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Crea una nuova regola che applica un'etichettatura alla feature ogni volta che supera il filtro. |

### Vedi anche

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


