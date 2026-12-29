---
title: "Klasse Rule"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Symbolizers.Rule klasse. Een door de gebruiker gedefinieerde regel voor RuleBasedSymbolizer"
type: docs
weight: 4370
url: /nl/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Een door de gebruiker gedefinieerde regel voor [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Bepaalt of "filter-rule" de symbolizer moet toepassen op het object. Als `true` wordt geretourneerd, wordt de symbolizer gebruikt; anders wordt het object overgeslagen. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Haalt een waarde op die aangeeft of deze regel een "else-rule" is. |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Haalt een waarde op die aangeeft of deze regel een "filter-rule" is. |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Symbolizer die op het object moet worden toegepast. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Maakt een nieuwe regel die een symbolizer toepast op het object wanneer het niet overeenkomt met een filterregel. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Maakt een nieuwe regel die een symbolizer toepast op het object wanneer het door het filter komt. |

### Zie ook

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


