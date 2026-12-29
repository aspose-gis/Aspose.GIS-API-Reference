---
title: "WarpOptions.CellWidth"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété WarpOptions. Spécifie une nouvelle largeur de la cellule raster dans les unités géoréférencées cibles. Si la valeur est définie à 0, la CellWidth est calculée automatiquement. La valeur par défaut est 0."
type: docs
weight: 30
url: /fr/net/aspose.gis.raster/warpoptions/cellwidth/
---
## WarpOptions.CellWidth property

Spécifie une nouvelle largeur de la cellule raster (dans les unités géoréférencées cibles). Si la valeur est définie à 0, le `CellWidth` est calculé automatiquement. La valeur par défaut est "0".

```csharp
public double CellWidth { get; set; }
```

## Remarques

Si la largeur de la cellule est définie à 0, la valeur sera prise à partir de la largeur de cellule originale ou calculée à partir de [`Width`](../width/). Notez que le `CellWidth` ne peut pas être utilisé avec [`Width`](../width/).

### Voir aussi

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


