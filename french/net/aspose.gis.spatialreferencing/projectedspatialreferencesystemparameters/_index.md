---
title: "Classe ProjectedSpatialReferenceSystemParameters"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystemParameters classe. Paramètres pour créer un SRS projeté. Certains paramètres ont des valeurs par défaut. Certains paramètres ont des valeurs par défaut raisonnables, donc vous n'avez pas besoin de les assigner uniquement. Si vous assignez `null` à ces paramètres, une valeur par défaut sera utilisée. ProjectionMethodName et Base n'ont pas de valeurs par défaut, vous devez assigner une valeur non nulle à ces propriétés."
type: docs
weight: 4680
url: /fr/net/aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/
---
## ProjectedSpatialReferenceSystemParameters class

Paramètres pour créer un SRS projeté. Certains paramètres ont des valeurs par défaut. Certains paramètres ont des valeurs par défaut raisonnables, donc vous n'avez pas besoin de les assigner uniquement. Si vous assignez `null` à ces paramètres, une valeur par défaut sera utilisée. [`ProjectionMethodName`](./projectionmethodname/) et [`Base`](./base/) n'ont pas de valeurs par défaut - vous devez assigner une valeur non `null` à ces propriétés.

```csharp
public class ProjectedSpatialReferenceSystemParameters
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [ProjectedSpatialReferenceSystemParameters](projectedspatialreferencesystemparameters/)() | Crée une nouvelle instance. |

## Propriétés

| Nom | Description |
| --- | --- |
| [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/axisesorder/) { get; set; } | Ordre des axes. Par défaut XY. |
| [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/base/) { get; set; } | SRS géographique de base (SRS auquel la projection est appliquée). Vous DEVEZ définir cette propriété à une valeur non `null` afin de créer un SRS valide, cette propriété n'a aucune valeur par défaut. |
| [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/linearunit/) { get; set; } | Unités à utiliser dans ce SRS. La valeur par défaut est [`Meter`](../unit/meter/). |
| [Name](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/name/) { get; set; } | Nom du SRS projeté. La valeur par défaut est "Unnamed". |
| [ProjectionMethodIdentifier](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodidentifier/) { get; set; } | Identifiant de la méthode de projection. Il n'existe aucune valeur par défaut, vous pouvez définir ce paramètre à une valeur non `null` si vous souhaitez attacher un identifiant à la projection. Si vous le faites, il vous revient de vous assurer que l'identifiant correspond au nom de la méthode de projection (le nom de la méthode de projection ne changera pas lorsque vous définirez cette propriété). |
| [ProjectionMethodName](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/projectionmethodname/) { get; set; } | Nom de la méthode de projection. Il n'y a aucune valeur par défaut et vous DEVEZ définir ce paramètre à une valeur non `null`, car un SRS projeté sans nom de projection est inutile. |
| [XAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/xaxis/) { get; set; } | Axe décrivant la dimension X (horizontale). Par défaut, l'axe pointe vers l'est. |
| [YAxis](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/yaxis/) { get; set; } | Axe décrivant la dimension Y (verticale). Par défaut, l'axe pointe vers le nord. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/addprojectionparameter/)(string, double) | Ajoute un paramètre de projection à ce SRS. Si un paramètre portant ce nom a déjà été ajouté, il est mis à jour. |
| [GetProjectionParameter](../../aspose.gis.spatialreferencing/projectedspatialreferencesystemparameters/getprojectionparameter/)(string) | Obtient le paramètre de projection avec le nom spécifié. |

### Voir aussi

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)


