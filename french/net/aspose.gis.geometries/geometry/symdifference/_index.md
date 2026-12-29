---
title: "Geometry.SymDifference"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Construit une différence symétrique entre cette géométrie et une géométrie spécifiée"
type: docs
weight: 380
url: /fr/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Construit une différence symétrique entre cette géométrie et une géométrie spécifiée.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie avec laquelle calculer la différence symétrique. |

### Valeur de retour

Une géométrie qui représente la différence symétrique de cette géométrie et d'un argument. La géométrie résultante contient l'ensemble des points présents dans l'une des géométries mais pas dans les deux.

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


