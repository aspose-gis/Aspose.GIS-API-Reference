---
title: "Extent.GetTransformed"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Extent. Retourne une nouvelle étendue dans le SpatialReferenceSystem spécifié qui contient cette étendue"
type: docs
weight: 150
url: /fr/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Retourne une nouvelle étendue dans le [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) spécifié qui contient cette étendue.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) vers lequel transformer. |

### Valeur de retour

Le résultat de la transformation de cette étendue vers le SRS spécifié.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| NotSupportedException | La transformation vers le SRS fourni n'est pas prise en charge. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Échec de la transformation. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de cette étendue est `null`. |

### Voir aussi

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


