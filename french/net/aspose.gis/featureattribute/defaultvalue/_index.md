---
title: "FeatureAttribute.DefaultValue"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété FeatureAttribute. Obtient ou définit une valeur pour l'attribut qui indique des données manquantes"
type: docs
weight: 50
url: /fr/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Obtient ou définit une valeur pour l'attribut, qui indique des données manquantes.

```csharp
public object DefaultValue { get; set; }
```

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | L'attribut est verrouillé. |
| InvalidOperationException | L'attribut n'autorise pas les valeurs `null`. |

## Remarques

Il s'agit de la valeur représentant une information manquante, lorsqu'un attribut n'autorise pas la valeur `null`. Pour les attributs qui autorisent les valeurs `null` ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` est `null` sauf si elle est explicitement modifiée.

### Voir aussi

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


