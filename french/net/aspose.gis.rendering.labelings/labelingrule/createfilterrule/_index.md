---
title: "LabelingRule.CreateFilterRule"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode LabelingRule. Crée une nouvelle règle qui applique un étiquetage à l'entité chaque fois qu'elle passe le filtre"
type: docs
weight: 20
url: /fr/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Crée une nouvelle règle qui applique un libellé à l'entité chaque fois qu'elle passe le filtre.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filter | Func`2 | Détermine quand l'étiquetage doit être utilisé. |
| labeling | Labeling | Étiquetage à appliquer. |

### Valeur de retour

Nouvel objet LabelingRule.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le filtre est `null`. |

### Voir aussi

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


