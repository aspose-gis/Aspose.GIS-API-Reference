---
title: "Feature.GetValueOrDefault"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Feature. Obtient la valeur d'un attribut ou DefaultValue si la valeur n'est pas définie ou est null"
type: docs
weight: 40
url: /fr/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Obtient la valeur d'un attribut, ou [`DefaultValue`](../../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Cette méthode convertit automatiquement la valeur au type demandé dans le paramètre de type générique.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Obtient la valeur d'un attribut, ou [`DefaultValue`](../../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| attributeName | String | Nom de l'attribut. |
| defaultValue | Objet | La valeur à retourner si la valeur de l'attribut est manquante. La valeur par défaut est `null`. |

### Valeur de retour

Valeur de l'attribut.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | Le nom de l'attribut est `null`. |
| ArgumentException | L'attribut portant ce nom n'existe pas dans cette couche. |
| InvalidOperationException | L'attribut n'est pas verrouillé. |
| InvalidOperationException | La valeur de cet attribut n'est pas définie pour cette feature. |

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Obtient la valeur d'un attribut, ou [`DefaultValue`](../../featureattribute/defaultvalue/) si la valeur n'est pas définie ou `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Paramètre | Description |
| --- | --- |
| T | Type souhaité pour la valeur. |
| attributeName | Nom de l'attribut. |
| defaultValue | La valeur à retourner si la valeur de l'attribut est manquante. |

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

Cette méthode convertit automatiquement la valeur au type demandé dans le paramètre de type générique.

### Voir aussi

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


