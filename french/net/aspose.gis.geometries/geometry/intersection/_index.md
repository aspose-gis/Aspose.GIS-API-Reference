---
title: "Geometry.Intersection"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Construit une intersection entre cette géométrie et une géométrie spécifiée"
type: docs
weight: 270
url: /fr/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

Construit une intersection entre cette géométrie et une géométrie spécifiée.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie avec laquelle calculer l'intersection. |

### Valeur de retour

Une géométrie qui représente l'intersection de cette géométrie et d'un argument. La géométrie résultante contient l'ensemble de points présent à la fois dans cette géométrie et dans l'argument.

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


