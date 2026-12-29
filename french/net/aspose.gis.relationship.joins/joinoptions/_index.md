---
title: "Classe JoinOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Relationship.Joins.JoinOptions. Options pour la jointure des couches"
type: docs
weight: 3930
url: /fr/net/aspose.gis.relationship.joins/joinoptions/
---
## JoinOptions class

Options pour la jointure des couches.

```csharp
public class JoinOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [JoinOptions](joinoptions/)() | Créer une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [ConditionComparer](../../aspose.gis.relationship.joins/joinoptions/conditioncomparer/) { get; set; } | Définit la manière dont les entités de deux couches sont liées dans une requête en spécifiant une logique à utiliser pour comparer les valeurs des entités. |
| [JoinAttributeName](../../aspose.gis.relationship.joins/joinoptions/joinattributename/) { get; set; } | Spécifie le nom d'un attribut de la couche jointe dont la valeur sera utilisée dans [`ConditionComparer`](./conditioncomparer/). |
| [JoinAttributeNames](../../aspose.gis.relationship.joins/joinoptions/joinattributenames/) { get; set; } | Spécifie une liste de noms d'attributs à joindre. Si elle est `null` ou vide, tous les attributs de la couche jointe seront joints. |
| [JoinedAttributesPrefix](../../aspose.gis.relationship.joins/joinoptions/joinedattributesprefix/) { get; set; } | Spécifie une chaîne préfixe pour les noms des attributs joints. La valeur par défaut est "joined_". |
| [TargetAttributeName](../../aspose.gis.relationship.joins/joinoptions/targetattributename/) { get; set; } | Spécifie le nom d'un attribut de la couche principale dont la valeur sera utilisée dans [`ConditionComparer`](./conditioncomparer/). |

### Voir aussi

* namespace [Aspose.Gis.Relationship.Joins](../../aspose.gis.relationship.joins/)
* assembly [Aspose.GIS](../../)


