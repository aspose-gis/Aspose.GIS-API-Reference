---
title: "IGeometry.Overlaps"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie chevauche une géométrie spécifiée"
type: docs
weight: 280
url: /fr/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

Détermine si cette géométrie se chevauche avec une géométrie spécifiée.

```csharp
public bool Overlaps(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatially overlaps" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si les géométries se chevauchent selon la matrice d'intersection DE-9IM. Deux géométries se chevauchent si elles ont certains, mais pas tous, les points intérieurs en commun et que l'intersection des géométries a la même dimension que les géométries elles‑elles. Pour deux géométries Point ou deux géométries Surface, cette méthode est équivalente à :

```csharp
this.Relate(other, "T*T***T**");
```

Pour deux géométries Line, cette méthode est équivalente à :

```csharp
this.Relate(other, "1*T***T**");
```

Pour deux géométries dont la [`Dimension`](../dimension/) n'est pas égale, cette méthode renvoie toujours `false`. Voir la spécification OpenGIS Simple Features pour plus de détails sur le DE-9IM et la relation \"spatially overlaps\".

### Voir aussi

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


