---
title: "Klasse RasterLayer"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Raster.RasterLayer klasse. Vertegenwoordigt een rasterlaag"
type: docs
weight: 3830
url: /nl/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Stelt een rasterlaag voor.

```csharp
public abstract class RasterLayer : IDisposable
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Haalt het aantal banden op in de rasterlaag. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Haalt de rastergrenzen op. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Haalt de cel- of pixelgrootte van het raster op. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Haalt de [`Driver`](./driver/) op die deze laag heeft geïnstantiëerd. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Haalt de hoogte van het raster in pixels op. Ook bekend als het aantal rijen. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Haalt de waarden op die de achtergrond of 'geen data' van het raster vertegenwoordigen. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Haalt een ruimtelijk referentiesysteem van het raster op. Kan `null` zijn als het onbekend is. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Haalt de x-coördinaat op van de linkerbovenhoek van het raster. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Haalt de y-coördinaat op van de linkerbovenhoek van het raster. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Haalt de breedte van het raster in pixels op. Ook bekend als het aantal kolommen. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Snijdt de rasterlaag bij met behulp van een bandmasker). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Snijdt de rasterlaag bij met behulp van een vorm (en bandmasker). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Vrijgeeft de resources die door de `RasterLayer` worden gebruikt. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Haalt een band op op basis van de opgegeven index. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Berekent een ruimtelijke omvang van deze laag. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Converteert de opgegeven kolom en rij naar de ruimtelijke coördinaat. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Bereken samenvattende statistieken bestaande uit aantal, som, gemiddelde, min, max. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Leest de waarden in de opgegeven cel. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Leest de waarden in het opgegeven blok als een één-dimensionale array. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Leest en verwerkt bandwaarden in een expressie. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Retourneert een string die het huidige object vertegenwoordigt. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Vervormt de rasterlaag naar een andere. |

### Zie ook

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


