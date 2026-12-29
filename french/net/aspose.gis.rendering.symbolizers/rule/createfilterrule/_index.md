---
title: "Rule.CreateFilterRule"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Rule. Crée une nouvelle règle qui applique un symboliseur à l'entité chaque fois qu'elle passe le filtre"
type: docs
weight: 20
url: /fr/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Crée une nouvelle règle qui applique un symboliseur à l'entité chaque fois qu'elle passe le filtre.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filter | Func`2 | Détermine quand le symboliseur doit être utilisé. |
| symbolizer | VectorSymbolizer | Symboliseur à appliquer. |

### Valeur de retour

Le nouvel objet Rule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le filtre est `null`. |

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


