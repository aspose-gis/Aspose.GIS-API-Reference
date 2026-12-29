---
title: "RasterLayer.Warp"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo RasterLayer. Deforma il livello raster in un altro"
type: docs
weight: 210
url: /it/net/aspose.gis.raster/rasterlayer/warp/
---
## RasterLayer.Warp method

Deforma il layer raster verso un altro.

```csharp
public RasterLayer Warp(WarpOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| opzioni | WarpOptions | Opzioni per la procedura di riproiezione. |

### Valore di ritorno

Il livello raster deformato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento non può essere nullo. Nome parametro: options. |
| ArgumentException | Sistema di riferimento spaziale di origine sconosciuto. |
| InvalidOperationException | Il livello originale non può essere un altro WarpRasterLayer. |

### Vedi anche

* class [WarpOptions](../../warpoptions/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


