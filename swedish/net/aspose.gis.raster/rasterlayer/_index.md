---
title: "Klass RasterLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Raster.RasterLayer-klass. Representerar ett rasterlager"
type: docs
weight: 3830
url: /sv/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Representerar ett rasterlager.

```csharp
public abstract class RasterLayer : IDisposable
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Hämtar antalet band i rasterlagret. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Hämtar rastergränserna. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Hämtar cell- eller pixelstorlek för rastern. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Hämtar den [`Driver`](./driver/) som skapade detta lager. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Hämtar rasterns höjd i pixlar. Den är också känd som radantal. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Hämtar värdena som representerar bakgrund eller 'ingen data' för rastern. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Hämtar ett rumsligt referenssystem för rastern. Kan vara `null` om det är okänt. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Hämtar x-koordinaten för rasterns övre vänstra hörn. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Hämtar y-koordinaten för rasterns övre vänstra hörn. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Hämtar rasterns bredd i pixlar. Den är också känd som kolumnantal. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Beskär rasterlagret med en bandmask). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Beskär rasterlagret med en form (och bandmask). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Frigör resurserna som används av `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Hämtar ett band med det angivna indexet. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Beräknar ett rumsligt omfång för detta lager. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Omvandlar den angivna kolumnen och raden till den rumsliga koordinaten. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Beräkna sammanfattande statistik bestående av antal, summa, medelvärde, min, max. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Läser värdena i den angivna cellen. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Läser värdena i det angivna blocket som en endimensionell array. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Läser och bearbetar bandvärden i ett uttryck. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Returnerar en sträng som representerar det aktuella objektet. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Transformerar rasterlagret till ett annat. |

### Se även

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


