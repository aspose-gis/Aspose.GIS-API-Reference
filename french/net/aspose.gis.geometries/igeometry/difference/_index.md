---
title: "IGeometry.Difference"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Soustrait une géométrie spécifiée de cette géométrie"
type: docs
weight: 170
url: /fr/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

Soustrait une géométrie spécifiée de cette géométrie.

```csharp
public IGeometry Difference(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie à soustraire. |

### Valeur de retour

Une géométrie qui représente la différence entre cette géométrie et un argument. La géométrie résultante contient l’ensemble de points présents dans cette géométrie mais pas dans l’argument.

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


