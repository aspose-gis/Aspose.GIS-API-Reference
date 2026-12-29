---
title: "Geometry.Difference"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Soustrait une géométrie spécifiée de cette géométrie."
type: docs
weight: 180
url: /fr/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


