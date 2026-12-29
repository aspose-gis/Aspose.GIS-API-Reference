---
title: "Geometry.GetDistanceTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Calcule la distance minimale entre cette géométrie et une géométrie spécifiée"
type: docs
weight: 240
url: /fr/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Calcule la distance minimale entre cette géométrie et une géométrie spécifiée.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie vers laquelle calculer la distance. |

### Valeur de retour

Si les deux géométries ne sont pas [`IsEmpty`](../isempty/), une distance entre les points les plus proches des géométries est renvoyée. Si au moins une géométrie est vide, -1 est renvoyé.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


