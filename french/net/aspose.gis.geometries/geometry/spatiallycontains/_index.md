---
title: "Geometry.SpatiallyContains"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si cette géométrie contient spatialement une géométrie spécifiée."
type: docs
weight: 360
url: /fr/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

Détermine si cette géométrie contient spatialement une géométrie spécifiée.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "contient spatialement" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si une géométrie contient une autre selon la matrice d'intersection DE-9IM. Cette méthode est équivalente à :

```csharp
other.Within(this);
```

### Voir aussi

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


