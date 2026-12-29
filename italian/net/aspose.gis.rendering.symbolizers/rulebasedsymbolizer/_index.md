---
title: "Classe RuleBasedSymbolizer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Applica un symbolizer alle geometrie delle feature secondo regole definite dall'utente"
type: docs
weight: 4380
url: /it/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Applica un simbolizzatore alle geometrie delle feature secondo regole definite dall'utente.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Il costruttore predefinito. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Ottiene il numero di regole. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Ottiene la regola all'indice specificato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Aggiunge una regola. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Aggiunge una nuova [`Rule`](../rule/). |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Aggiunge un symbolizer che sarà applicato alle feature che non corrispondono a nessuna regola di filtraggio. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Restituisce un enumeratore che itera attraverso le regole. |

### Vedi anche

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


