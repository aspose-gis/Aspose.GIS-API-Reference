---
title: "Classe Rule"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Rendering.Symbolizers.Rule. Una regola definita dall'utente per RuleBasedSymbolizer"
type: docs
weight: 4370
url: /it/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Una regola definita dall'utente per [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Determina se la "filter-rule" deve applicare il simbolizzatore alla feature. Se restituisce `true` il simbolizzatore viene usato; altrimenti la feature viene ignorata. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Restituisce un valore che indica se questa regola è "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Restituisce un valore che indica se questa regola è "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Simbolizzatore da applicare alla feature. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Crea una nuova regola che applica un simbolizzatore alla feature ogni volta che non corrisponde a nessuna regola di filtro. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Crea una nuova regola che applica un simbolizzatore alla feature ogni volta che supera il filtro. |

### Vedi anche

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


