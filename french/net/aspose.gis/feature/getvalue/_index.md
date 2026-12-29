---
title: "Feature.GetValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Obtient la valeur d'un attribut"
type: docs
weight: 30
url: /fr/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Obtient la valeur d'un attribut.

```csharp
public object GetValue(string attributeName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Nom de l'attribut. |

### Valeur de retour

Valeur de l'attribut.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le nom de l'attribut est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidOperationException | La valeur de cet attribut n'est pas définie pour cette feature. |

## Remarques

Si la couche n'exige pas que ses entités possèdent des valeurs pour tous les attributs définis pour la couche, cette méthode peut échouer avec InvalidOperationException lorsqu'une valeur manquante est demandée. Lors du travail avec de telles couches, envisagez d'utiliser [`GetValueOrDefault`](../getvalueordefault/).

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Obtient la valeur d'un attribut.

```csharp
public T GetValue<T>(string attributeName)
```

| Paramètre | Description |
| --- | --- |
| T | Type souhaité pour la valeur. |
| attributeName | Nom de l'attribut. |

### Valeur de retour

Valeur de l'attribut.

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

Cette méthode convertit automatiquement la valeur vers le type demandé dans le paramètre de type générique.  Si la couche n'exige pas que ses entités possèdent des valeurs pour tous les attributs définis pour la couche, cette méthode peut échouer avec InvalidOperationException lorsqu'une valeur manquante est demandée. Lors du travail avec de telles couches, envisagez d'utiliser [`GetValueOrDefault`](../getvalueordefault/).

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


