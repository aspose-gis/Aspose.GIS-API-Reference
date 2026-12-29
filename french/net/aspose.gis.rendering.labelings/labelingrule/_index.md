---
title: "Classe LabelingRule"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Labelings.LabelingRule. Une règle définie par l'utilisateur pour RuleBasedLabeling"
type: docs
weight: 4080
url: /fr/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Une règle définie par l'utilisateur pour [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Détermine si la "filter-rule" doit appliquer un libellé à l'entité. Si elle renvoie `true`, le libellé est utilisé ; sinon, l'entité est ignorée. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Obtient une valeur indiquant si cette règle est une "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Obtient une valeur indiquant si cette règle est une "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Libellé à appliquer à l'entité. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Crée une nouvelle règle qui applique un libellé à l'entité chaque fois qu'elle ne correspond à aucune règle de filtrage. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Crée une nouvelle règle qui applique un libellé à l'entité chaque fois qu'elle passe le filtre. |

### Voir aussi

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


