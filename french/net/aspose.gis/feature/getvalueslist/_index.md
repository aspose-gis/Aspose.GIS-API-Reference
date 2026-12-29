---
title: "Feature.GetValuesList"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Obtient les valeurs d'une séquence d'attributs sous forme de liste."
type: docs
weight: 70
url: /fr/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Obtient les valeurs d'une séquence d'attributs sous forme de liste.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Paramètre | Description |
| --- | --- |
| T | Type souhaité pour les valeurs. |
| attributeName | Nom de l'attribut. |
| separator | Une chaîne utilisée pour séparer le nom de l'attribut et la valeur d'index de la séquence. |
| count | Nombre de valeurs à retourner (les valeurs manquantes sont remplissées avec null). |

### Valeur de retour

Liste des valeurs des attributs dont les noms diffèrent selon la valeur d'index de la séquence.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le nom de l'attribut est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidOperationException | La valeur de cet attribut n'est pas définie pour cette feature. |
| InvalidCastException | Le type demandé n'implémente pas IConvertible. |
| InvalidCastException | La valeur de l'attribut est `null`, mais le type demandé est un type valeur. |
| FormatException | Échec de la conversion car la valeur est dans un format incorrect. |
| OverflowException | Échec de la conversion en raison d'un dépassement. |

## Remarques

Cette méthode utilise [`GetValue`](../getvalue/) pour obtenir une valeur unique. Ainsi, elle convertit automatiquement la valeur vers le type demandé dans le paramètre de type générique. Si l'attribut avec l'index 0 n'est pas trouvé, elle générera une ArgumentException.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


