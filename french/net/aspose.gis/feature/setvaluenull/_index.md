---
title: "Feature.SetValueNull"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Définit la valeur de l'attribut à null"
type: docs
weight: 110
url: /fr/net/aspose.gis/feature/setvaluenull/
---
## Feature.SetValueNull method

Définit la valeur de l'attribut sur `null`.

```csharp
public void SetValueNull(string attributeName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Le nom de l'attribut. |

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidOperationException | La valeur de cet attribut ne peut pas être Null. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| ArgumentNullException | Le nom de l'attribut est `null`. |

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


