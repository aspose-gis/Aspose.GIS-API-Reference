---
title: "Classe RuleBasedLabeling"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Rendering.Labelings.RuleBasedLabeling. Applique un libellé à l'entité selon des règles définies par l'utilisateur"
type: docs
weight: 4140
url: /fr/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

Applique un libellé à l'entité selon des règles définies par l'utilisateur.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | Obtient le nombre de règles. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | Obtient la règle à l'index spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | Ajoute une règle. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | Ajoute un nouveau [`LabelingRule`](../labelingrule/). |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | Ajoute un étiquetage qui sera appliqué aux entités qui ne correspondent à aucune règle de filtrage. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | Renvoie un énumérateur qui parcourt les règles. |

### Voir aussi

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


