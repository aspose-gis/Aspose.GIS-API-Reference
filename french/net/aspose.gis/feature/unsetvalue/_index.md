---
title: "Feature.UnsetValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Supprime la valeur de l'attribut de cette entité"
type: docs
weight: 130
url: /fr/net/aspose.gis/feature/unsetvalue/
---
## Feature.UnsetValue method

Supprime la valeur de l'attribut de cette entité.

```csharp
public void UnsetValue(string attributeName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Nom de l'attribut. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidOperationException | La valeur de cet attribut ne peut pas être réinitialisée. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| ArgumentNullException | Le nom de l'attribut est `null`. |

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


