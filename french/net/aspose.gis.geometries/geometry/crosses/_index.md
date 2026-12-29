---
title: "Geometry.Crosses"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si cette géométrie et une géométrie spécifiée se croisent"
type: docs
weight: 170
url: /fr/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Détermine si cette géométrie et une géométrie spécifiée se croisent.

```csharp
public bool Crosses(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "croise spatialement" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si les géométries se croisent selon la matrice d'intersection DE-9IM. Deux géométries se croisent si elles partagent certains, mais pas tous, les points intérieurs et que la dimension de l'intersection est inférieure à la dimension d'au moins l'une des géométries. Ainsi : deux [`LineString`](../../linestring/) se croisent s'ils forment la lettre « X », un LineString et un [`Polygon`](../../polygon/) se croisent si le LineString traverse l'intérieur d'un Polygone. Voir la spécification OpenGIS Simple Features pour plus de détails sur le DE-9IM et la relation "spatially crosses".

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


