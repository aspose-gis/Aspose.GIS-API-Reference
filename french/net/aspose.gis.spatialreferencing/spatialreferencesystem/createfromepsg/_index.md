---
title: "SpatialReferenceSystem.CreateFromEpsg"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée un système de référence spatiale basé sur le code EPSG spécifié"
type: docs
weight: 10
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromepsg/
---
## SpatialReferenceSystem.CreateFromEpsg method

Créez un système de référence spatiale basé sur le code EPSG spécifié.

```csharp
public static SpatialReferenceSystem CreateFromEpsg(int epsg)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| epsg | Int32 | Code EPSG du système de référence spatiale. |

### Valeur de retour

Un nouveau système de référence spatiale avec le code EPSG spécifié.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentOutOfRangeException | L'argument n'est pas positif. |
| NotSupportedException | Le code EPSG spécifié est inconnu. |

### Voir aussi

* method [TryCreateFromEpsg](../trycreatefromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


