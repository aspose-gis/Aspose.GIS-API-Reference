---
title: "Enum SpatialReferenceSystemMode"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Enum Aspose.Gis.SpatialReferenceSystemMode. Spécifie un mode d'écriture du système de référence spatiale (SRS) dans la base de données s'il s'agit d'un SRS inconnu"
type: docs
weight: 4470
url: /fr/net/aspose.gis/spatialreferencesystemmode/
---
## SpatialReferenceSystemMode enumeration

Spécifie un mode d'écriture du système de référence spatiale (SRS) dans la base de données si c'est un SRS inconnu.

```csharp
public enum SpatialReferenceSystemMode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| ThrowException | `0` | Lancez des exceptions si le SRS est inconnu pour la base de données. |
| WriteInSystemTable | `1` | Écrivez les informations du SRS dans la table système si le SRS est inconnu pour la base de données. |
| SetupToZero | `2` | Définissez le SRID d'une géométrie à « zéro » si le SRS est inconnu pour la base de données. |

### Voir aussi

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


