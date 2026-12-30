---
title: "Klass Rule"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Symbolizers.Rule klass. En användardefinierad regel för RuleBasedSymbolizer"
type: docs
weight: 4370
url: /sv/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

En användardefinierad regel för [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Bestämmer om "filter-rule" ska tillämpa symbolizer på objektet. Om den returnerar `true` används symbolizer; annars hoppas objektet över. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Hämtar ett värde som indikerar om denna regel är "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Hämtar ett värde som indikerar om denna regel är "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Symbolizer att tillämpa på objektet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Skapar en ny regel som tillämpar en symbolizer på objektet när den inte matchar någon filterregel. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Skapar en ny regel som tillämpar en symbolizer på objektet när den passerar filtret. |

### Se även

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


