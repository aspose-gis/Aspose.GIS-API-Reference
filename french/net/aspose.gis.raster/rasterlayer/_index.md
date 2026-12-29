---
title: "Classe RasterLayer"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Raster.RasterLayer. Représente une couche raster"
type: docs
weight: 3830
url: /fr/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Représente une couche raster.

```csharp
public abstract class RasterLayer : IDisposable
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Obtient le nombre de bandes dans la couche raster. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Obtient les limites du raster. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Obtient la taille de la cellule ou du pixel du raster. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Obtient le [`Driver`](./driver/) qui a instancié cette couche. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Obtient la hauteur du raster en pixels. Elle est également connue sous le nom de nombre de lignes. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Obtient les valeurs qui représentent l'arrière-plan ou « no data » du raster. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Obtient un système de référence spatiale du raster. Peut être `null` s'il est inconnu. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Obtient la coordonnée x du coin supérieur gauche du raster. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Obtient la coordonnée y du coin supérieur gauche du raster. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Obtient la largeur du raster en pixels. Elle est également connue sous le nom de nombre de colonnes. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Recadre la couche raster en utilisant un masque de bande). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Recadre la couche raster en utilisant une forme géométrique (et un masque de bande). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Libère les ressources utilisées par le `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Obtient une bande par l'index spécifié. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Calcule l'étendue spatiale de cette couche. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Convertit la colonne et la ligne spécifiées en coordonnées spatiales. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Calcule les statistiques récapitulatives comprenant le compte, la somme, la moyenne, le minimum, le maximum. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Lit les valeurs dans la cellule spécifiée. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Lit les valeurs dans le bloc spécifié sous forme de tableau unidimensionnel. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Lit et traite les valeurs de bande dans une expression. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Renvoie une chaîne qui représente l'objet actuel. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Déforme la couche raster vers une autre. |

### Voir aussi

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


