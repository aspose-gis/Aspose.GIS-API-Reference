---
title: "Feature.GetValues"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Retourne les valeurs de tous les attributs dans un tableau"
type: docs
weight: 50
url: /fr/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Renvoie les valeurs de tous les attributs dans un tableau.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| valeurs | Object[] | Le tableau dans lequel copier les valeurs des attributs. |
| defaultValue | Objet | La valeur à retourner si la valeur de l'attribut est manquante (non définie). La valeur par défaut est `null`. Envisagez d'utiliser 'DBNull.Value' pour différencier les valeurs 'non définies' et '`null`'. |

### Valeur de retour

Un certain nombre d'attributs ont été copiés.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |

## Remarques

Les attributs de valeurs de la fonction sont copiés dans le tableau de valeurs passé en paramètre. Pour les attributs dont la valeur n'est pas définie, le paramètre 'unsetValue' spécifié est retourné. La longueur du tableau de valeurs n'a pas besoin de correspondre au nombre d'attributs de la fonction. Si la longueur du tableau est supérieure au nombre d'attributs, toutes les valeurs d'attribut sont copiées dans le tableau ; si elle est inférieure, seules le nombre d'éléments du tableau de valeurs sont copiés, en commençant par la valeur d'attribut d'ordre 0.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


