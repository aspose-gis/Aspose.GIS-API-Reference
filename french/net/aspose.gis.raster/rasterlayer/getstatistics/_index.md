---
title: "RasterLayer.GetStatistics"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Méthode RasterLayer. Calcule les statistiques récapitulatives comprenant le nombre, la somme, la moyenne, le minimum et le maximum"
type: docs
weight: 160
url: /fr/net/aspose.gis.raster/rasterlayer/getstatistics/
---
## RasterLayer.GetStatistics method

Calcule les statistiques récapitulatives comprenant le compte, la somme, la moyenne, le minimum, le maximum.

```csharp
public RasterStatistics GetStatistics(int bandIndex = 0, bool excludeNodataValue = true)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| bandIndex | Int32 | L'index de la bande. Le comptage commence à 0. |
| excludeNodataValue | Booléen | Permet d'exclure les valeurs 'nodata'. Si 'excludeNodataValue' est défini sur false, alors tous les pixels sont pris en compte. |

### Valeur de retour

Les statistiques récapitulatives.

### Voir aussi

* class [RasterStatistics](../../rasterstatistics/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


