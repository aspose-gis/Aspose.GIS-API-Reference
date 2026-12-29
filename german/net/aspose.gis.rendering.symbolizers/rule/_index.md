---
title: "Klasse Rule"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Symbolizers.Rule Klasse. Eine benutzerdefinierte Regel für RuleBasedSymbolizer"
type: docs
weight: 4370
url: /de/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Eine benutzerdefinierte Regel für [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Bestimmt, ob die "filter-rule" den Symbolizer auf das Feature anwenden soll. Wenn `true` zurückgegeben wird, wird der Symbolizer verwendet; andernfalls wird das Feature übersprungen. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Ermittelt einen Wert, der angibt, ob diese Regel eine "else-rule" ist. |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Ermittelt einen Wert, der angibt, ob diese Regel eine "filter-rule" ist. |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Symbolizer, der auf das Feature angewendet wird. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Erstellt eine neue Regel, die einen Symbolizer auf das Feature anwendet, wann immer es keiner Filterregel entspricht. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Erstellt eine neue Regel, die einen Symbolizer auf das Feature anwendet, wann immer es den Filter besteht. |

### Siehe auch

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


