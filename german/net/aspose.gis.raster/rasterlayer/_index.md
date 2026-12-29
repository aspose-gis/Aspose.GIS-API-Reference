---
title: "Klasse RasterLayer"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Raster.RasterLayer Klasse. Stellt eine Rasterebene dar"
type: docs
weight: 3830
url: /de/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Stellt eine Rasterebene dar.

```csharp
public abstract class RasterLayer : IDisposable
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Liefert die Anzahl der Bänder in der Rasterebene. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Liefert die Rastergrenzen. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Liefert die Zell- oder Pixelgröße des Rasters. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Liefert den [`Driver`](./driver/), der diese Ebene erstellt hat. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Liefert die Höhe des Rasters in Pixeln. Auch bekannt als Zeilenanzahl. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Liefert die Werte, die den Hintergrund oder 'keine Daten' des Rasters darstellen. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Liefert ein räumliches Referenzsystem des Rasters. Kann `null` sein, wenn es unbekannt ist. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Liefert die x-Koordinate der oberen linken Ecke des Rasters. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Liefert die y-Koordinate der oberen linken Ecke des Rasters. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Liefert die Breite des Rasters in Pixeln. Auch bekannt als Spaltenanzahl. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Schneidet die Rasterebene mit einer Bandmaske zu). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Schneidet die Rasterebene mit einer Form (und Bandmaske) zu. |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Gibt die von `RasterLayer` verwendeten Ressourcen frei. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Liefert ein Band anhand des angegebenen Index. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Berechnet den räumlichen Umfang dieser Ebene. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Konvertiert die angegebene Spalte und Zeile in die räumliche Koordinate. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Berechnet zusammenfassende Statistiken bestehend aus Anzahl, Summe, Mittelwert, Minimum, Maximum. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Liest die Werte in der angegebenen Zelle. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Liest die Werte im angegebenen Block als eindimensionales Array. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Liest und verarbeitet Bandwerte in einem Ausdruck. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Gibt eine Zeichenkette zurück, die das aktuelle Objekt darstellt. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Verformt das Raster-Layer zu einem anderen. |

### Siehe auch

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)


