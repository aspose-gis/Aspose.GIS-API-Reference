---
title: "Feature.SetValues"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Définit de nouvelles valeurs pour tous les attributs. Envisagez également d'utiliser la méthode CopyValues pour simplifier la définition des valeurs en un seul appel"
type: docs
weight: 120
url: /fr/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Définit de nouvelles valeurs pour tous les attributs. Envisagez également d'utiliser la méthode [`CopyValues`](../copyvalues/) pour simplifier la définition des valeurs en un seul appel.

```csharp
public int SetValues(object[] values)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| valeurs | Object[] | Le tableau des nouvelles valeurs. |

### Valeur de retour

Le nombre de valeurs d'attribut définies.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument ne peut pas être `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidCastException | Le type de la valeur n'implémente pas IConvertible. |
| FormatException | Échec de la conversion car la valeur est dans un format incorrect. |
| OverflowException | Échec de la conversion en raison d'un dépassement. |

## Remarques

Cette méthode convertit chaque valeur automatiquement au type de l'attribut. La longueur du tableau de valeurs n'a pas besoin de correspondre au nombre d'attributs de l'entité. Si la longueur du tableau est supérieure au nombre d'attributs, toutes les valeurs du tableau sont copiées dans les attributs ; si elle est inférieure, seules le nombre de valeurs correspondant à la longueur du tableau sont copiées dans les attributs, en commençant à la valeur d'attribut d'ordre 0.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


