---
title: "IGeometry.SymDifference"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Construit une différence symétrique entre cette géométrie et une géométrie spécifiée"
type: docs
weight: 330
url: /fr/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


