---
title: "Feature.GetValuesDump"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Retourne les valeurs de tous les attributs dans un tableau. Envisagez d'utiliser la méthode GetValues pour éviter une allocation mémoire supplémentaire."
type: docs
weight: 60
url: /fr/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Retourne les valeurs de tous les attributs dans un tableau. Envisagez d'utiliser la méthode [`GetValues`](../getvalues/) pour éviter une allocation mémoire supplémentaire.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| defaultValue | Objet | La valeur à retourner si la valeur de l'attribut est manquante (non définie). La valeur par défaut est `null`. Envisagez d'utiliser 'DBNull.Value' pour différencier les valeurs 'non définies' et '`null`'. |

### Valeur de retour

Un nouveau tableau dans lequel copier les valeurs des attributs.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L’argument est `null`. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |

## Remarques

Les attributs de valeurs de la feature sont copiés dans le tableau de valeurs passé en paramètre. Pour les attributs dont la valeur n'est pas définie, le paramètre 'unsetValue' spécifié est renvoyé.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


