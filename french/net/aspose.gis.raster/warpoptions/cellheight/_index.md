---
title: "WarpOptions.CellHeight"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété WarpOptions. Spécifie une nouvelle hauteur de la cellule raster dans les unités géoréférencées cibles. Si la valeur est définie à 0, le CellHeight est calculé automatiquement. La valeur par défaut est 0."
type: docs
weight: 20
url: /fr/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Spécifie une nouvelle hauteur de la cellule raster (dans les unités géoréférencées cibles). Si la valeur est définie à 0, le `CellHeight` est calculé automatiquement. La valeur par défaut est "0".

```csharp
public double CellHeight { get; set; }
```

## Remarques

Si la hauteur est définie à 0, la valeur sera prise à partir de la hauteur de cellule originale ou calculée à partir de [`Height`](../height/). Notez que le `CellHeight` ne peut pas être utilisé avec [`Height`](../height/).

### Voir aussi

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


