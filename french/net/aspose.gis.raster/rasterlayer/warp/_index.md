---
title: "RasterLayer.Warp"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RasterLayer. Déforme la couche raster vers une autre"
type: docs
weight: 210
url: /fr/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Déforme la couche raster vers une autre.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| options | WarpOptions | Options pour la procédure de reprojection. |

### Valeur de retour

La couche raster déformée.

### Exceptions

| exception | condition |
| --- | --- |
| ArgumentNullException | L'argument ne peut pas être nul. Nom du paramètre : options. |
| ArgumentException | Système de référence spatiale source inconnu. |
| InvalidOperationException | La couche d'origine ne peut pas être un autre WarpRasterLayer. |

### Voir aussi

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


