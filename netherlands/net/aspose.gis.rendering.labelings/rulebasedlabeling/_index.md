---
title: "Klasse RuleBasedLabeling"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Rendering.Labelings.RuleBasedLabeling klasse. Past een labeling toe op een object volgens door de gebruiker gedefinieerde regels"
type: docs
weight: 4140
url: /nl/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

Past een labeling toe op een feature volgens door de gebruiker gedefinieerde regels.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | De standaardconstructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | Haalt het aantal regels op. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | Haalt de regel op op de opgegeven index. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | Voegt een regel toe. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | Voegt een nieuwe [`LabelingRule`](../labelingrule/) toe. |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | Voegt een labeling toe die wordt toegepast op objecten die niet overeenkomen met een filterregel. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | Retourneert een enumerator die door de regels iterereert. |

### Zie ook

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


