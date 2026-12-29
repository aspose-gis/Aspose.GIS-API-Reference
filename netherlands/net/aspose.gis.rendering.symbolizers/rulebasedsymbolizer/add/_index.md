---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "RuleBasedSymbolizer methode. Voegt een nieuwe Rule toe"
type: docs
weight: 40
url: /nl/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Voegt een nieuwe [`Rule`](../../rule/) toe.

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filter | Func`2 | Bepaalt wanneer de symbolizer moet worden toegepast op een feature. |
| symbolizer | VectorSymbolizer | Symbolizer die moet worden toegepast op een feature wanneer *filter* true retourneert. |

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Voegt een regel toe.

```csharp
public void Add(Rule rule)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| regel | Rule | Regel om toe te voegen. |

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Argument is `null`. |

### Zie ook

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


