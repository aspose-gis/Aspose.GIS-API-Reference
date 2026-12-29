---
title: "Geometry.Covers"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si cette géométrie couvre une géométrie spécifiée"
type: docs
weight: 160
url: /fr/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Détermine si cette géométrie couvre une géométrie spécifiée.

```csharp
public bool Covers(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatially covers" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si une géométrie couvre une autre selon la matrice d'intersection DE-9IM. Une géométrie couvre une autre si elle contient chaque point de l'autre géométrie. Cette méthode est similaire à [`SpatiallyContains`](../../igeometry/spatiallycontains/), mais renvoie `true` plus souvent, car elle ne fait pas la distinction entre les points intérieurs et les points de frontière. Ainsi, si la géométrie A se trouve sur la frontière de la géométrie B, [`SpatiallyContains`](../../igeometry/spatiallycontains/) renvoie `false`, tandis que cette méthode renvoie `true`. Cette méthode est équivalente à :

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Voir aussi

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


