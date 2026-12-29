---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode SpatialReferenceSystem. Crée un SRS projeté à partir de paramètres personnalisés"
type: docs
weight: 380
url: /fr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Créez un SRS projeté à partir de paramètres personnalisés.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| paramètres | ProjectedSpatialReferenceSystemParameters | Paramètres à partir desquels créer. |
| identifiant | Identifiant | Identifiant qui sera attaché au SRS. Attacher un Identifiant ne modifiera pas les autres paramètres du SRS. Il vous appartient de garantir la cohérence de l'identifiant et des paramètres du SRS. |

### Valeur de retour

Nouveau SRS projeté.

### Exceptions

| exception | condition |
| --- | --- |
| InvalidOperationException | Le SRS de base dans les paramètres est `null`. La méthode de projection dans les paramètres est `null`. |

### Voir aussi

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


