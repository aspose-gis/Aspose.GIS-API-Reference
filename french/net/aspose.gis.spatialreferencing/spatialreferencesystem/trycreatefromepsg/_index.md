---
title: "SpatialReferenceSystem.TryCreateFromEpsg"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée un système de référence spatiale basé sur le code EPSG spécifié"
type: docs
weight: 400
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatefromepsg/
---
## SpatialReferenceSystem.TryCreateFromEpsg method

Créez un système de référence spatiale basé sur le code EPSG spécifié.

```csharp
public static bool TryCreateFromEpsg(int epsg, out SpatialReferenceSystem value)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| epsg | Int32 | Code EPSG du système de référence spatiale. |
| valeur | SpatialReferenceSystem& | Lorsque cette méthode renvoie `true`, elle contient un SRS avec le code EPSG spécifié ; sinon, elle contient `null`. |

### Valeur de retour

`true` si le code EPSG spécifié est connu et que le SRS a été créé ; `false` sinon.

### Voir aussi

* method [CreateFromEpsg](../createfromepsg/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


