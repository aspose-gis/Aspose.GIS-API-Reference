---
title: "Klasse LabelingRule"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule Klasse. Eine benutzerdefinierte Regel für RuleBasedLabeling."
type: docs
weight: 4080
url: /de/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Eine benutzerdefinierte Regel für [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Bestimmt, ob die "filter-rule" das Beschriften des Features anwenden soll. Gibt `true` zurück, wird das Beschriften verwendet; andernfalls wird das Feature übersprungen. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Ermittelt einen Wert, der angibt, ob diese Regel eine "else-rule" ist. |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Ermittelt einen Wert, der angibt, ob diese Regel eine "filter-rule" ist. |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Beschriftung, die auf das Feature angewendet werden soll. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Erstellt eine neue Regel, die ein Beschriften auf das Feature anwendet, wenn es keiner Filterregel entspricht. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Erstellt eine neue Regel, die ein Beschriften auf das Feature anwendet, wenn es den Filter besteht. |

### Siehe auch

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


