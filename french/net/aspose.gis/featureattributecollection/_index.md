---
title: "Classe FeatureAttributeCollection"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.FeatureAttributeCollection. Un FeatureAttributeCollection définit quels attributs sont disponibles pour un Feature."
type: docs
weight: 1640
url: /fr/net/aspose.gis/featureattributecollection/
---
## FeatureAttributeCollection class

Un `FeatureAttributeCollection` définit quels attributs sont disponibles pour un [`Feature`](../feature/).

```csharp
public sealed class FeatureAttributeCollection : IEnumerable<FeatureAttribute>
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis/featureattributecollection/count/) { get; } | Obtient le nombre d'attributs dans un [`Feature`](../feature/). |
| [IsLocked](../../aspose.gis/featureattributecollection/islocked/) { get; } | Obtient une valeur indiquant si cette collection d'attributs est verrouillée. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; set; } | Obtient ou définit le [`FeatureAttribute`](../featureattribute/) à l'index spécifié. |
| [Item](../../aspose.gis/featureattributecollection/item/) { get; } | Obtient ou définit le [`FeatureAttribute`](../featureattribute/) avec un nom spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Add](../../aspose.gis/featureattributecollection/add/)(FeatureAttribute) | Ajoute un attribut à la collection. |
| [Contains](../../aspose.gis/featureattributecollection/contains/)(string) | Détermine si la collection d'attributs contient un attribut avec le nom spécifié. |
| [GetEnumerator](../../aspose.gis/featureattributecollection/getenumerator/)() | Renvoie un énumérateur qui parcourt la collection. |
| [IndexOf](../../aspose.gis/featureattributecollection/indexof/)(string) | Recherche l'attribut et renvoie son indice zéro. |
| [Lock](../../aspose.gis/featureattributecollection/lock/)() | Verrouille cette collection d'attributs pour empêcher d'autres modifications. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove)(int) | Supprime l'attribut de la collection. |
| [Remove](../../aspose.gis/featureattributecollection/remove/#remove_1)(string) | Supprime l'attribut de la collection. |

### Voir aussi

* class [FeatureAttribute](../featureattribute/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


