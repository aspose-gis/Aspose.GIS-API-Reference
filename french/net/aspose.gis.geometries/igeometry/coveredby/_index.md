---
title: "IGeometry.CoveredBy"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie est couverte par une géométrie spécifiée"
type: docs
weight: 140
url: /fr/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

Détermine si cette géométrie est couverte par une géométrie spécifiée.

```csharp
public bool CoveredBy(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie est "spatialement couverte par" une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si une géométrie est couverte par une autre selon la matrice d'intersection DE-9IM. Cette méthode est équivalente à:

```csharp
other.Covers(this);
```

### Voir aussi

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


