---
title: "RuleBasedSymbolizer.Add"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RuleBasedSymbolizer. Ajoute une nouvelle Rule"
type: docs
weight: 40
url: /fr/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Ajoute une nouvelle [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filter | Func`2 | Détermine quand le symboliseur doit être appliqué à une entité. |
| symbolizer | VectorSymbolizer | Symboliseur à appliquer à une entité lorsque *filter* renvoie vrai. |

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Ajoute une règle.

```csharp
public void Add(Rule rule)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| règle | Rule | Règle à ajouter. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |

### Voir aussi

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


