---
title: "WarpOptions.Height"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Propriété WarpOptions. Spécifie la hauteur du raster de sortie en pixels et colonnes. Si la valeur est définie à 0, la hauteur est calculée automatiquement. La valeur par défaut est 0."
type: docs
weight: 50
url: /fr/net/aspose.gis.raster/warpoptions/height/
---
## WarpOptions.Height property

Spécifie la hauteur raster de sortie en pixels et colonnes. Si la valeur est définie à 0, la hauteur est calculée automatiquement. La valeur par défaut est "0".

```csharp
public int Height { get; set; }
```

## Remarques

Si la hauteur est définie à 0, la valeur sera prise à partir de la hauteur originale ou calculée à partir de [`CellHeight`](../cellheight/). Notez que le `Height` ne peut pas être utilisé avec [`CellHeight`](../cellheight/).

### Voir aussi

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


