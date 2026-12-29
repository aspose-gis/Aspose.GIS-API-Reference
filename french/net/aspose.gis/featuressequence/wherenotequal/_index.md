---
title: "FeaturesSequence.WhereNotEqual"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode FeaturesSequence. Sélectionne les entités dont la valeur d'attribut n'est pas égale à la valeur fournie"
type: docs
weight: 120
url: /fr/net/aspose.gis/featuressequence/wherenotequal/
---
## FeaturesSequence.WhereNotEqual&lt;T&gt; method

Sélectionne les features dont la valeur d'attribut n'est pas égale à la valeur fournie.

```csharp
public virtual FeaturesSequence WhereNotEqual<T>(string attributeName, T value)
```

| Paramètre | Description |
| --- | --- |
| T | Type de la valeur à comparer. |
| attributeName | Attribut à filtrer. |
| valeur | Valeur à comparer. |

### Valeur de retour

Entités avec une valeur d'attribut différente de la valeur fournie.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentException | Aucun attribut de ce nom n'existe dans cette séquence d'entités. |

### Voir aussi

* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


