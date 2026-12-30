---
title: "Klass DatabaseDriverOptions"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.DatabaseDriverOptions-klass. Alternativ för en DatabaseDriver"
type: docs
weight: 1420
url: /sv/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Alternativ för en [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestämmer om en oavslutad LinearRing ska stängas i varje geometri. Standardvärde är `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestämmer om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärde är `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestämmer om närliggande punkter ska tas bort i varje geometri. Standardvärde är `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestämmer avstånd för [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Standardvärdet är `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | En tolerans att använda för att linjärisera kurvgeometrier. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | En [`PrecisionModel`](../precisionmodel/) som kommer att tillämpas på M-koordinaten när geometrier läggs till i [`VectorLayer`](../vectorlayer/) eller när de läses från [`VectorLayer`](../vectorlayer/). Standardvärdet är [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestämmer om punkter som ligger på samma segment ska tas bort i varje geometri. Standardvärde är `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestämmer avstånd för [`SimplifySegments`](../driveroptions/simplifysegments/). Standardvärdet är `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Bestämmer hur den okända geometriens SRS för databasen ska hanteras när de läggs till i lagret. Standardvärdet är ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestämmer om omvandling av polygon eller multipolygon till linestring är tillåten. Standardvärde är `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | En [`PrecisionModel`](../precisionmodel/) som kommer att tillämpas på X- och Y-koordinater när geometrier läggs till i [`VectorLayer`](../vectorlayer/) eller när de läses från [`VectorLayer`](../vectorlayer/). Standardvärdet är [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | En [`PrecisionModel`](../precisionmodel/) som kommer att tillämpas på Z-koordinaten när geometrier läggs till i [`VectorLayer`](../vectorlayer/) eller när de läses från [`VectorLayer`](../vectorlayer/). Standardvärdet är [`Exact`](../precisionmodel/exact/). |

### Se även

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


