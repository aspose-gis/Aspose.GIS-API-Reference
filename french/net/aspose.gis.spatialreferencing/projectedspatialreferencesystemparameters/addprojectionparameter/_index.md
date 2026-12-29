---
title: "ProjectedSpatialReferenceSystemParameters.AddProjectionParameter"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "ProjectedSpatialReferenceSystemParameters method. Ajoute un paramètre de projection à ce SRS. Si un paramètre portant ce nom a déjà été ajouté, le mettre à jour."
type: docs
weight: 100
url: /fr/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/
---
## ProjectedSpatialReferenceSystemParameters.AddProjectionParameter method

Ajoute un paramètre de projection à ce SRS. Si un paramètre portant ce nom a déjà été ajouté, il est mis à jour.

```csharp
public void AddProjectionParameter(string parameterName, double value)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| parameterName | String | Nom du paramètre de projection. |
| value | Double | Valeur du paramètre. L’unité de la valeur doit être dans [`LinearUnit`](../linearunit/) ou [`AngularUnit`](../../geographicspatialreferencesystem/angularunit/) de [`Base`](../base/). |

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *parameterName* est nul. |

### Voir aussi

* class [ProjectedSpatialReferenceSystemParameters](../)
* namespace [Aspose.Gis.SpatialReferencing](../../projectedspatialreferencesystemparameters/)
* assembly [Aspose.GIS](../../../)


