---
title: "Geometry.Relate"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode Geometry. Détermine si la matrice d’intersection DE9IM de cette géométrie et d’une géométrie spécifiée correspond au motif fourni"
type: docs
weight: 300
url: /fr/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Détermine si la matrice d'intersection DE-9IM de cette géométrie et d'une géométrie spécifiée correspond au modèle fourni.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| autre | IGeometry | Une géométrie. |
| intersectionPatternMatrix | String | Un motif avec lequel faire correspondre. Il doit s’agir d’une chaîne de longueur égale à 9. Chaque caractère de la chaîne représente la dimension attendue d’une intersection : caractère 0 – entre les intérieurs des géométries. caractère 1 – entre l’intérieur de cette géométrie et la frontière d’une autre géométrie. caractère 2 – entre l’intérieur de cette géométrie et l’extérieur d’une autre géométrie. caractère 3 – entre la frontière de cette géométrie et l’intérieur d’une autre géométrie. caractère 4 – entre les frontières des géométries. caractère 5 – entre la frontière de cette géométrie et l’extérieur d’une autre géométrie. caractère 6 – entre l’extérieur de cette géométrie et l’intérieur d’une autre géométrie. caractère 7 – entre l’extérieur de cette géométrie et la frontière d’une autre géométrie. caractère 8 – entre les extérieurs des géométries. Les valeurs possibles de chaque caractère sont : * – toute valeur ; F – aucune intersection ; T – toute intersection ; 0 – intersection ponctuelle (p. ex. point partagé) ; 1 – intersection linéaire (p. ex. segment partagé) ; 2 – intersection surfacique (p. ex. partie partagée d’un polygone) ; Par exemple, un motif d’intersection "F0*******" signifie qu’il ne doit pas y avoir d’intersection entre les intérieurs des géométries et que l’intersection entre les frontières des géométries doit être un point. Voir la spécification OpenGIS Simple Features pour plus de détails sur le motif de la matrice d’intersection. |

### Valeur de retour

`true` if this intersection matrix matches patter; `false` otherwise.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | *other* est `null`. |
| ArgumentException | L'une des géométries est invalide d'une manière qui empêche l'opération de se terminer. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) des géométries n'est pas équivalent. Vous pouvez utiliser [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) afin de convertir les géométries vers le même système de référence spatiale. |

## Remarques

Cette méthode construit la matrice d'intersection DE-9IM et la compare au modèle. Voir la spécification OpenGIS Simple Features pour plus de détails sur la matrice d'intersection DE-9IM.

## Exemples

Le code suivant :

```csharp
geometry.Relate(other, "T*F**FFF*");
```

détectera si les géométries sont spatialement égales.

### Voir aussi

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


