---
title: "FeatureAttributeCollection.Item"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "FeatureAttributeCollection propriété. Obtient ou définit le FeatureAttribute à l'index spécifié"
type: docs
weight: 30
url: /fr/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Obtient ou définit le [`FeatureAttribute`](../../featureattribute/) à l'index spécifié.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Paramètre | Description |
| --- | --- |
| indice | L'index basé sur zéro de l'attribut à obtenir ou définir. |

### Valeur de retour

L'attribut à l'index spécifié.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | L'indice est hors limites. |
| InvalidOperationException | Tentative de modification d'une collection verrouillée. |

### Voir aussi

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Obtient ou définit le [`FeatureAttribute`](../../featureattribute/) avec un nom spécifié.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Paramètre | Description |
| --- | --- |
| nom | Nom des attributs. |

### Valeur de retour

L'attribut avec le nom spécifié, ou `null` s'il n'est pas trouvé.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le nom de l'attribut est `null`. |

### Voir aussi

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


