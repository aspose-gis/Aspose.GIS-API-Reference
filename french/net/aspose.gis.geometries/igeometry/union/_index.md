---
title: "IGeometry.Union"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Unifie cette géométrie et une géométrie spécifiée"
type: docs
weight: 370
url: /fr/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

Unit cette géométrie et une géométrie spécifiée.

```csharp
public IGeometry Union(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie avec laquelle fusionner. |

### Valeur de retour

Une géométrie qui représente l'union de cette géométrie et d'un argument. La géométrie résultante contient l'ensemble des points présents dans cette géométrie ou dans l'argument.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *other* est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


