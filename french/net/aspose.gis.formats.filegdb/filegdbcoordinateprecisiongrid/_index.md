---
title: "Classe FileGdbCoordinatePrecisionGrid"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid classe. Une grille de précision de coordonnées à l'intérieur d'une couche FileGDB"
type: docs
weight: 1840
url: /fr/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Une grille de précision de coordonnées à l'intérieur d'une couche FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Obtient ou définit l'origine de la coordonnée M. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Obtient ou définit l'échelle de la coordonnée M. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Obtient ou définit l'origine de la coordonnée X. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Obtient ou définit l'échelle des coordonnées X et Y. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Obtient ou définit l'origine de la coordonnée Y. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Obtient ou définit l'origine de la coordonnée Z. Si elle est définie sur `null`, la valeur par défaut est utilisée. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Obtient ou définit l'échelle de la coordonnée Z. Si elle est définie sur `null`, la valeur par défaut est utilisée. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Crée un nouveau `FileGdbCoordinatePrecisionGrid` de sorte que toutes les valeurs à l'intérieur d'un rectangle soient représentables. |

## Remarques

La grille de précision des coordonnées définit le domaine valide et la résolution des coordonnées dans la couche FileGDB. L'origine définit le chemin vers la grille de précision des coordonnées dans l'espace. L'échelle définit la résolution (plus l'échelle est grande, plus les valeurs écrites sont précises). La grille de précision spécifie la plage valide des valeurs pour les coordonnées :

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Chaque coordonnée du [`VectorLayer`](../../aspose.gis/vectorlayer/) doit se situer dans cette plage. Les coordonnées situées en dehors de la plage peuvent provoquer des erreurs de lecture ultérieures et seront mal traitées par ArcGIS. Si vous ne spécifiez aucune propriété (les laisser à `null`), les valeurs par défaut seront utilisées. Les valeurs par défaut dépendent du [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) du [`VectorLayer`](../../aspose.gis/vectorlayer/). Pour les [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) géographiques, les valeurs par défaut sont :

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Pour les [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) projetés, les valeurs par défaut sont :

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

où `XYTolerance`, `ZTolerance` et `MTolerance` sont des valeurs provenant de [`FileGdbOptions`](../filegdboptions/).

### Voir aussi

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


