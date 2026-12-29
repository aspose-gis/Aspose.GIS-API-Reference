---
title: "WarpOptions.CellHeight"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà WarpOptions. Specifica una nuova altezza della cella raster in unità georiferite di destinazione. Se il valore è impostato a 0, la CellHeight viene calcolata automaticamente. Il valore predefinito è 0."
type: docs
weight: 20
url: /it/net/aspose.gis.raster/warpoptions/cellheight/
---
## WarpOptions.CellHeight property

Specifica una nuova altezza della cella raster (in unità georiferite di destinazione). Se il valore è impostato a 0, la `CellHeight` viene calcolata automaticamente. Il valore predefinito è "0".

```csharp
public double CellHeight { get; set; }
```

## Osservazioni

Se l'altezza è impostata a 0, il valore verrà preso dall'altezza originale della cella o calcolato da [`Height`](../height/). Nota che `CellHeight` non può essere usato con [`Height`](../height/).

### Vedi anche

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


