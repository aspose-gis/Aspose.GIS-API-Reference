---
title: "FeaturesSequence.WhereLinq"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FeaturesSequence. Combine les critères de sélection en une seule requête en utilisant linq"
type: docs
weight: 110
url: /fr/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Combinaison des critères de sélection en une seule requête à l'aide de linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| filteringPredicate | Func`2 | Fonction lambda pour le filtrage. |

### Valeur de retour

Entités dont la valeur d'attribut satisfait les conditions de sélection.

### Exceptions

| exception | condition |
| --- | --- |
| NullReferenceException | Si la séquence de base est `null` ou que le prédicat est `null`. |

### Voir aussi

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


