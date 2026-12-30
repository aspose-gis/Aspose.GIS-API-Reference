---
title: "Klass KmlOptions"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.Kml.KmlOptions-klass. Drivrutinsspecifika alternativ för KML-formatet"
type: docs
weight: 2050
url: /sv/net/aspose.gis.formats.kml/kmloptions/
---
## KmlOptions class

Drivrutinsspecifika alternativ för KML-format.

```csharp
public class KmlOptions : DriverOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [KmlOptions](kmloptions/)() | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AltitudeMode](../../aspose.gis.formats.kml/kmloptions/altitudemode/) { get; set; } | Tillåter dig att ange AltitudeModes som ska användas för KML-geometrier |
| [AutoId](../../aspose.gis.formats.kml/kmloptions/autoid/) { get; set; } | Autogenerera id:n |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestämmer om en oavslutad LinearRing ska stängas i varje geometri. Standardvärde är `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestämmer om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärde är `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestämmer om närliggande punkter ska tas bort i varje geometri. Standardvärde är `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestämmer avståndet för [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardvärde är `0`. |
| [DocumentId](../../aspose.gis.formats.kml/kmloptions/documentid/) { get; set; } | Används för att ange id för rot-'Document'-noden |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | En tolerans att använda för att linjärisera kurvgeometrier. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestämmer om punkter som ligger på samma segment ska tas bort i varje geometri. Standardvärde är `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestämmer avståndet för [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardvärde är `0`. |
| [SymbolToReplaceInvalidChars](../../aspose.gis.formats.kml/kmloptions/symboltoreplaceinvalidchars/) { get; set; } | Bestämmer vilken symbol som ska användas för att ersätta ogiltiga tecken vid läsning. Ersättning hoppas över om värdet är '\0'. Som standard är värdet '\0'-tecken. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestämmer om omvandling av polygon eller multipolygon till linestring är tillåten. Standardvärde är `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinater när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Se även

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Kml](../../aspose.gis.formats.kml/)
* assembly [Aspose.GIS](../../)


