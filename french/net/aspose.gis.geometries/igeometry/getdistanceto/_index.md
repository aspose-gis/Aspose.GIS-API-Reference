---
title: "IGeometry.GetDistanceTo"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Calcule la distance minimale entre cette géométrie et une géométrie spécifiée"
type: docs
weight: 230
url: /fr/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


