---
title: "Klasse LabelingRule"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule klasse. Een door de gebruiker gedefinieerde regel voor RuleBasedLabeling"
type: docs
weight: 4080
url: /nl/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Een door de gebruiker gedefinieerde regel voor [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Bepaalt of "filter-rule" labeling op het object moet toepassen. Als `true` wordt geretourneerd, wordt labeling gebruikt; anders wordt het object overgeslagen. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Haalt een waarde op die aangeeft of deze regel een "else-rule" is. |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Haalt een waarde op die aangeeft of deze regel een "filter-rule" is. |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Labeling die op het object moet worden toegepast. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Maakt een nieuwe regel die een labeling op een object toepast wanneer het niet overeenkomt met een filterregel. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Maakt een nieuwe regel die een labeling op een object toepast wanneer het door het filter komt. |

### Zie ook

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


