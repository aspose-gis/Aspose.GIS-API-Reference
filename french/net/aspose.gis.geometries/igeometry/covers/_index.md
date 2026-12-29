---
title: "IGeometry.Covers"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie couvre une géométrie spécifiée"
type: docs
weight: 150
url: /fr/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si une géométrie couvre une autre selon la matrice d'intersection DE-9IM. Une géométrie couvre une autre si elle contient chaque point de l'autre géométrie. Cette méthode est similaire à [`SpatiallyContains`](../spatiallycontains/), mais renvoie `true` plus souvent, car elle ne fait pas la distinction entre les points intérieurs et les points de bordure. Ainsi, si la géométrie A se trouve sur la bordure de la géométrie B, [`SpatiallyContains`](../spatiallycontains/) renvoie `false`, tandis que cette méthode renvoie `true`. Cette méthode est équivalente à :

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Voir aussi

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


