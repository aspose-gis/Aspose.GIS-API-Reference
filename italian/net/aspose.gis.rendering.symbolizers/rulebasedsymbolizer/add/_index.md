---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo RuleBasedSymbolizer. Aggiunge una nuova Rule"
type: docs
weight: 40
url: /it/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Aggiunge una nuova [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filtro | Func`2 | Determina quando il simbolizzatore dovrebbe essere applicato a una feature. |
| symbolizer | VectorSymbolizer | Simbolizzatore da applicare a una feature quando *filter* restituisce true. |

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Aggiunge una regola.

```csharp
public void Add(Rule rule)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| regola | Rule | Regola da aggiungere. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |

### Vedi anche

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


