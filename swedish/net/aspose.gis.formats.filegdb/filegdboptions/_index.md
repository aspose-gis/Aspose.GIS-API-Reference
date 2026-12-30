---
title: "Klass FileGdbOptions"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.FileGdb.FileGdbOptions-klass. Drivrutinsspecifika alternativ för FileGDB-formatet."
type: docs
weight: 1860
url: /sv/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

Drivrutinsspecifika alternativ för FileGDB-formatet.

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestämmer om en oavslutad LinearRing ska stängas i varje geometri. Standardvärde är `false`. |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | Ett koordinatprecisionsgallret att använda i ett nytt lager. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestämmer om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärde är `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestämmer om närliggande punkter ska tas bort i varje geometri. Standardvärde är `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestämmer avståndet för [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardvärde är `0`. |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | Om koordinaterna ska ligga inom giltigt intervall. |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | Förväntad geometrityp för lagret. Om detta alternativ är satt tillåter vi endast att lägga till geometrier av denna typ. |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | Namn på geometrifältet. |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | Kan geometrier i lagret ha 'm'-koordinat. Som standard är true. |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | Kan geometrier i lagret ha 'z'-koordinat. Som standard är true. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | En tolerans att använda för att linjärisera kurvgeometrier. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | M-snappningstolerans. |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | Namn på objekt-ID-fältet. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestämmer om punkter som ligger på samma segment ska tas bort i varje geometri. Standardvärde är `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestämmer avståndet för [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardvärde är `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestämmer om omvandling av polygon eller multipolygon till linestring är tillåten. Standardvärde är `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinater när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | X- och Y-snappningstolerans. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Z-snappningstolerans. |

### Se även

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


