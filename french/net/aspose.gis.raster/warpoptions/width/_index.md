---
title: "WarpOptions.Width"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété WarpOptions. Spécifie la largeur du raster de sortie en pixels et colonnes. Si la valeur est définie à 0, la largeur est calculée automatiquement. La valeur par défaut est 0."
type: docs
weight: 80
url: /fr/net/aspose.gis.raster/warpoptions/width/
---
## WarpOptions.Width property

Spécifie la largeur du raster de sortie en pixels et en colonnes. Si la valeur est définie à 0, la largeur est calculée automatiquement. La valeur par défaut est "0".

```csharp
public int Width { get; set; }
```

## Remarques

Si la largeur est définie à 0, la valeur sera prise à partir de la largeur originale ou calculée à partir de [`CellWidth`](../cellwidth/). Notez que le `Width` ne peut pas être utilisé avec [`CellWidth`](../cellwidth/).

### Voir aussi

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


