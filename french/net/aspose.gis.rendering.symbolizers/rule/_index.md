---
title: "Classe Rule"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Symbolizers.Rule. Une règle définie par l'utilisateur pour RuleBasedSymbolizer"
type: docs
weight: 4370
url: /fr/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Une règle définie par l'utilisateur pour [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Détermine si la "filter-rule" doit appliquer le symboliseur à l'entité. Si elle renvoie `true`, le symboliseur est utilisé ; sinon, l'entité est ignorée. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Obtient une valeur indiquant si cette règle est une "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Obtient une valeur indiquant si cette règle est une "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Symboliseur à appliquer à l'entité. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Crée une nouvelle règle qui applique un symboliseur à l'entité chaque fois qu'elle ne correspond à aucune règle de filtre. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Crée une nouvelle règle qui applique un symboliseur à l'entité chaque fois qu'elle passe le filtre. |

### Voir aussi

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


