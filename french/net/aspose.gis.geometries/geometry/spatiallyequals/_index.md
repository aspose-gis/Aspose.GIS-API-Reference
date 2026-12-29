---
title: "Geometry.SpatiallyEquals"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si cette géométrie est spatialement égale à une géométrie spécifiée"
type: docs
weight: 370
url: /fr/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Détermine si cette géométrie est spatialement égale à une géométrie spécifiée.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatially equals" à la géométrie spécifiée. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste l'égalité en termes de matrice d'intersection DE-9IM. Elle ne dépend pas de l'ordre des composants (par exemple l'ordre des anneaux intérieurs dans un polygone), des valeurs Z et M. En gros, elle vérifie que deux géométries occupent le même « espace » lorsqu'elles sont projetées sur un espace bidimensionnel. Cette méthode est équivalente à :

```csharp
this.Relate(other, "T*F**FFF*");
```

Voir la spécification OpenGIS Simple Features pour plus de détails sur le DE-9IM.

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


