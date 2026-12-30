---
title: "Klass RuleBasedSymbolizer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Tillämpar en symbolizer på funktionsgeometrier enligt användardefinierade regler"
type: docs
weight: 4380
url: /sv/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Tillämpar en symbolizer på funktionsgeometrier enligt användardefinierade regler.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Standardkonstruktören. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Hämtar antalet regler. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Hämtar regeln på det angivna indexet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Lägger till en regel. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Lägger till ny [`Rule`](../rule/). |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Lägger till en symbolizer som kommer att tillämpas på funktioner som inte matchar någon filtreringsregel. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Returnerar en enumerator som itererar genom regler. |

### Se även

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


