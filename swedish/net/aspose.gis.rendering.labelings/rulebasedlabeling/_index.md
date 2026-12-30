---
title: "Klass RuleBasedLabeling"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Rendering.Labelings.RuleBasedLabeling-klass. Tillämpar en märkning på objektet enligt användardefinierade regler"
type: docs
weight: 4140
url: /sv/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

Tillämpar en etikettering på en funktion enligt användardefinierade regler.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | Standardkonstruktören. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | Hämtar antalet regler. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | Hämtar regeln på det angivna indexet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | Lägger till en regel. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | Lägger till ny [`LabelingRule`](../labelingrule/). |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | Lägger till en märkning som kommer att tillämpas på funktioner som inte matchar någon filtreringsregel. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | Returnerar en enumerator som itererar genom regler. |

### Se även

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


