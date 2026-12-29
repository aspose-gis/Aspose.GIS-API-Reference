---
title: "Classe RuleBasedSymbolizer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Applique un symbolizer aux géométries des entités selon des règles définies par l'utilisateur"
type: docs
weight: 4380
url: /fr/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Applique un symboliseur aux géométries des entités selon des règles définies par l'utilisateur.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Obtient le nombre de règles. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Obtient la règle à l'index spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Ajoute une règle. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Ajoute une nouvelle [`Rule`](../rule/). |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Ajoute un symbolizer qui sera appliqué aux entités qui ne correspondent à aucune règle de filtrage. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Renvoie un énumérateur qui parcourt les règles. |

### Voir aussi

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


