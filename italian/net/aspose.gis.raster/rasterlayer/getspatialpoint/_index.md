---
title: "RasterLayer.GetSpatialPoint"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo RasterLayer. Converte la colonna e la riga specificate nella coordinata spaziale"
type: docs
weight: 150
url: /it/net/aspose.gis.raster/rasterlayer/getspatialpoint/
---
## RasterLayer.GetSpatialPoint method

Converte la colonna e la riga specificate nella coordinata spaziale.

```csharp
public IPoint GetSpatialPoint(int cellX, int cellY)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| cellX | Int32 | Il valore per la colonna (coordinata x). La numerazione inizia da 0. |
| cellY | Int32 | Il valore per la riga (coordinata y). La numerazione inizia da 0. |

### Valore di ritorno

Restituisce la coordinata x dell'angolo superiore sinistro dato una colonna e una riga.

## Osservazioni

Se uno dei parametri viene passato fuori dall'intervallo della rispettiva dimensione del raster, restituirà coordinate al di fuori del raster assumendo che la griglia del raster sia applicabile al di fuori dei limiti del raster.

### Vedi anche

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [RasterLayer](../)
* namespace [Aspose.Gis.Raster](../../rasterlayer/)
* assembly [Aspose.GIS](../../../)


