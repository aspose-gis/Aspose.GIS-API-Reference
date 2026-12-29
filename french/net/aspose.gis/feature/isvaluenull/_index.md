---
title: "Feature.IsValueNull"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Détermine si l'attribut spécifié a été explicitement défini sur une valeur nulle"
type: docs
weight: 80
url: /fr/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Détermine si l'attribut spécifié a été explicitement défini sur la valeur `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Nom de l'attribut. |

### Valeur de retour

`true` si la valeur de l'attribut est `null` ; sinon, `false`.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| ArgumentNullException | Le nom de l'attribut est `null`. |

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


