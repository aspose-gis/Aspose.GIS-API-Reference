---
title: "Classe RasterLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Classe Aspose.Gis.Raster.RasterLayer. Rappresenta un layer raster"
type: docs
weight: 3830
url: /it/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Rappresenta un livello raster.

```csharp
public abstract class RasterLayer : IDisposable
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Restituisce il numero di bande nel layer raster. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Restituisce i limiti del raster. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Restituisce la dimensione della cella o del pixel del raster. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Restituisce il [`Driver`](./driver/) che ha istanziato questo layer. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Restituisce l'altezza del raster in pixel. È anche conosciuta come conteggio delle righe. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Restituisce i valori che rappresentano lo sfondo o 'nessun dato' del raster. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Restituisce un sistema di riferimento spaziale del raster. Può essere `null` se è sconosciuto. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Restituisce la coordinata x dell'angolo superiore sinistro del raster. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Restituisce la coordinata y dell'angolo superiore sinistro del raster. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Restituisce la larghezza del raster in pixel. È anche conosciuta come conteggio delle colonne. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Ritaglia il layer raster usando una maschera di banda). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Ritaglia il layer raster usando una forma geometrica (e maschera di banda). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Rilascia le risorse utilizzate da `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Restituisce una banda tramite l'indice specificato. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Calcola l'estensione spaziale di questo layer. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Converte la colonna e la riga specificate nella coordinata spaziale. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Calcola le statistiche riepilogative composte da conteggio, somma, media, minimo, massimo. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Legge i valori nella cella specificata. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Legge i valori nel blocco specificato come array monodimensionale. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Legge e elabora i valori di banda in un'espressione. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Restituisce una stringa che rappresenta l'oggetto corrente. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Deforma il layer raster verso un altro. |

### Vedi anche

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


