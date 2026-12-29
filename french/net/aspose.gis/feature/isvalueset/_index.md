---
title: "Feature.IsValueSet"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Vérifie si la valeur de l'attribut est définie dans cette entité"
type: docs
weight: 90
url: /fr/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Vérifie si la valeur de l'attribut est définie dans cette entité.

```csharp
public bool IsValueSet(string attributeName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Nom de l'attribut. |

### Valeur de retour

`true` si la valeur de l'attribut spécifié est définie ; sinon, `false`.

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


