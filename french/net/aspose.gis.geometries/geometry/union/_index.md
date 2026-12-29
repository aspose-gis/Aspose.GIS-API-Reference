---
title: "Geometry.Union"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Fusionne cette géométrie avec une géométrie spécifiée"
type: docs
weight: 440
url: /fr/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


