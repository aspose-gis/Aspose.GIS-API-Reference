---
title: "IGeometry.Disjoint"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode IGeometry. Détermine si cette géométrie est disjointe d'une géométrie spécifiée"
type: docs
weight: 180
url: /fr/net/aspose.gis.geometries/igeometry/disjoint/
---
## IGeometry.Disjoint method

Détermine si cette géométrie est disjointe d'une géométrie spécifiée.

```csharp
public bool Disjoint(IGeometry other)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |

### Valeur de retour

`true` si cette géométrie "spatialement disjointe" d'une autre géométrie. `false` sinon.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) des géométries ne sont pas équivalents. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode teste si des géométries sont disjointes selon la matrice d'intersection DE-9IM. En gros, elle teste que deux géométries n'ont aucun point commun. Cette méthode est équivalente à :

```csharp
this.Relate(other, "FF*FF****");
```

Voir la spécification OpenGIS Simple Features pour plus de détails sur le DE-9IM.

### Voir aussi

* method [Intersects](../intersects/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


