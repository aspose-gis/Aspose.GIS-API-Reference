---
title: "Klass MapInfoTabOptions"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.MapInfoTab.MapInfoTabOptions-klass. Drivrutinsspecifika alternativ för MapInfo Tab-formatet"
type: docs
weight: 2250
url: /sv/net/aspose.gis.formats.mapinfotab/mapinfotaboptions/
---
## MapInfoTabOptions class

Drivrutinsspecifika alternativ för MapInfo Tab-format.

```csharp
public class MapInfoTabOptions : DriverOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [MapInfoTabOptions](mapinfotaboptions/)() | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BlockSize](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/blocksize/) { get; set; } | Blockstorlek för '*.map'-filer (multiplar av 512). Standardvärde är 16384. Giltiga värden: 512 till 32256. |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestämmer om en oavslutad LinearRing ska stängas i varje geometri. Standardvärde är `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestämmer om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärde är `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestämmer om närliggande punkter ska tas bort i varje geometri. Standardvärde är `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestämmer avståndet för [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardvärde är `0`. |
| [IsIgnoreWrongData](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/isignorewrongdata/) { get; set; } | Bestämmer om vi ska kasta ett undantag vid arbete med fel data eller sätta standardvärden för den |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | En tolerans att använda för att linjärisera kurvgeometrier. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestämmer om punkter som ligger på samma segment ska tas bort i varje geometri. Standardvärde är `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestämmer avståndet för [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardvärde är `0`. |
| [TextStringAttribute](../../aspose.gis.formats.mapinfotab/mapinfotaboptions/textstringattribute/) { get; set; } | Anger namnet på attributet som representerar texten för det grafiska objektet 'Text'. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../../aspose.gis/gisexception/). |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestämmer om omvandling av polygon eller multipolygon till linestring är tillåten. Standardvärde är `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinater när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Se även

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.MapInfoTab](../../aspose.gis.formats.mapinfotab/)
* assembly [Aspose.GIS](../../)


