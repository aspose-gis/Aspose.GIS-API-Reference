---
title: "Feature.SetValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Définit une nouvelle valeur pour un attribut."
type: docs
weight: 100
url: /fr/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Définit une nouvelle valeur pour un attribut.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Paramètre | Description |
| --- | --- |
| T | Le type de la valeur. |
| attributeName | Le nom de l'attribut. |
| valeur | La valeur de l'attribut. |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le nom de l'attribut est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidCastException | Le type de la valeur n'implémente pas IConvertible. |
| FormatException | Échec de la conversion car la valeur est dans un format incorrect. |
| OverflowException | Échec de la conversion en raison d'un dépassement. |

## Remarques

Cette méthode convertit automatiquement la valeur au type de l'attribut.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


