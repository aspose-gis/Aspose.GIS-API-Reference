---
title: "Classe WarpOptions"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Classe Aspose.Gis.Raster.WarpOptions. Options pour le warping raster"
type: docs
weight: 3870
url: /fr/net/aspose.gis.raster/warpoptions/
---
## WarpOptions class

Options pour le redressement raster.

```csharp
public class WarpOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [WarpOptions](warpoptions/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CellHeight](../../aspose.gis.raster/warpoptions/cellheight/) { get; set; } | Spécifie une nouvelle hauteur de la cellule raster (dans les unités géoréférencées cibles). Si la valeur est définie à 0, le [`CellHeight`](./cellheight/) est calculé automatiquement. La valeur par défaut est "0". |
| [CellWidth](../../aspose.gis.raster/warpoptions/cellwidth/) { get; set; } | Spécifie une nouvelle largeur de la cellule raster (dans les unités géoréférencées cibles). Si la valeur est définie à 0, le [`CellWidth`](./cellwidth/) est calculé automatiquement. La valeur par défaut est "0". |
| [DefaultSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/defaultspatialreferencesystem/) { get; set; } | Spécifie une valeur pour une référence spatiale source si elle est manquante. |
| [Height](../../aspose.gis.raster/warpoptions/height/) { get; set; } | Spécifie la hauteur raster de sortie en pixels et colonnes. Si la valeur est définie à 0, la hauteur est calculée automatiquement. La valeur par défaut est "0". |
| [TargetExtent](../../aspose.gis.raster/warpoptions/targetextent/) { get; set; } | Spécifie les limites du calque raster à déformer. Si la valeur est `null`, l'étendue est calculée pendant la déformation pour inclure toutes les cellules du raster. |
| [TargetSpatialReferenceSystem](../../aspose.gis.raster/warpoptions/targetspatialreferencesystem/) { get; set; } | Spécifie la référence spatiale cible. Si la valeur est `null`, la référence spatiale par défaut ou source est utilisée. |
| [Width](../../aspose.gis.raster/warpoptions/width/) { get; set; } | Spécifie la largeur du raster de sortie en pixels et en colonnes. Si la valeur est définie à 0, la largeur est calculée automatiquement. La valeur par défaut est "0". |

### Voir aussi

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


