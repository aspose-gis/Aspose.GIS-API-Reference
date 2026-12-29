---
title: "RasterLayer.GetSpatialPoint"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RasterLayer. Convertit la colonne et la ligne spécifiées en coordonnées spatiales."
type: docs
weight: 150
url: /fr/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Convertit la colonne et la ligne spécifiées en coordonnées spatiales.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| cellX | Int32 | La valeur pour la colonne (coordonnée x). Le comptage commence à 0. |
| cellY | Int32 | La valeur pour la ligne (coordonnée y). Le comptage commence à 0. |

### Valeur de retour

Renvoie la coordonnée x du coin supérieur gauche à partir d'une colonne et d'une ligne.

## Remarques

Si l'un des paramètres est passé en dehors de la plage de la dimension respective du raster, la méthode renverra des coordonnées situées en dehors du raster en supposant que la grille du raster est applicable au‑delà des limites du raster.

### Voir aussi

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


