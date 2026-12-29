---
title: "Geometry.Touches"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si cette géométrie et une géométrie spécifiée se touchent"
type: docs
weight: 430
url: /fr/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Détermine si cette géométrie et une géométrie spécifiée se touchent.

```csharp
public bool Touches(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatially touches" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si les géométries se touchent selon la matrice d'intersection DE-9IM. Deux géométries se touchent si elles ont au moins un point de bordure en commun, mais aucun point intérieur. C’est‑à‑dire : deux [`LineString`](../../linestring/)s se touchent si elles partagent un point d'extrémité, mais ne partagent pas de segment, deux polygones se touchent s'ils partagent une partie de la bordure extérieure ou intérieure, mais leurs intérieurs ne se chevauchent pas. Cette méthode est équivalente à :

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Voir la spécification OpenGIS Simple Features pour plus de détails sur la matrice DE-9IM et la relation "spatially touches".

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


