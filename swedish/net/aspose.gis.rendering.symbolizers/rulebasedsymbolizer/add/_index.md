---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS för .NET API-referens"
description: "RuleBasedSymbolizer-metod. Lägger till en ny Regel"
type: docs
weight: 40
url: /sv/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Lägger till en ny [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filter | Func`2 | Bestämmer när symboliseraren ska tillämpas på ett objekt. |
| symbolizer | VectorSymbolizer | Symboliserare att tillämpa på ett objekt när *filter* returnerar true. |

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Lägger till en regel.

```csharp
public void Add(Rule rule)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| regel | Rule | Regel att lägga till. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


