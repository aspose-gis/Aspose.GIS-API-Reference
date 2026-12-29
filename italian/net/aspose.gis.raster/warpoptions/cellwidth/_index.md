---
title: "WarpOptions.CellWidth"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà WarpOptions. Specifica una nuova larghezza della cella raster in unità georiferite di destinazione. Se il valore è impostato a 0, la CellWidth viene calcolata automaticamente. Il valore predefinito è 0."
type: docs
weight: 30
url: /it/net/aspose.gis.raster/warpoptions/cellwidth/
---
## WarpOptions.CellWidth property

Specifica una nuova larghezza della cella raster (in unità georiferite di destinazione). Se il valore è impostato a 0, la `CellWidth` viene calcolata automaticamente. Il valore predefinito è "0".

```csharp
public double CellWidth { get; set; }
```

## Osservazioni

Se la larghezza della cella è impostata a 0, il valore verrà preso dalla larghezza originale della cella o calcolato da [`Width`](../width/). Nota che `CellWidth` non può essere usato con [`Width`](../width/).

### Vedi anche

* class [WarpOptions](../)
* namespace [Aspose.Gis.Raster](../../warpoptions/)
* assembly [Aspose.GIS](../../../)


