---
title: "Klass LabelingRule"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule-klass. En användardefinierad regel för RuleBasedLabeling"
type: docs
weight: 4080
url: /sv/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

En användardefinierad regel för [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Bestämmer om "filter-rule" ska tillämpa märkning på objektet. Om den returnerar `true` används märkning; annars hoppas objektet över. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Hämtar ett värde som indikerar om denna regel är "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Hämtar ett värde som indikerar om denna regel är "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Märkning att tillämpa på objektet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Skapar en ny regel som tillämpar en märkning på objektet när den inte matchar någon filterregel. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Skapar en ny regel som tillämpar en märkning på objektet när den passerar filtret. |

### Se även

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


