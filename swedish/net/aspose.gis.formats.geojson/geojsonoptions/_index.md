---
title: "Klass GeoJsonOptions"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.GeoJson.GeoJsonOptions klass. Drivrutinsspecifika alternativ för GeoJSON-formatet"
type: docs
weight: 1900
url: /sv/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

Drivrutinsspecifika alternativ för GeoJSON‑formatet.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Skapa ny instans. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | Om JSon-arrayer av strängar, heltal eller reella tal ska exponeras som sträng. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | kontrollerar översättning av attribut: ja - hoppa över alla attribut |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Autogenerera id:n |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestämmer om en oavslutad LinearRing ska stängas i varje geometri. Standardvärde är `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestämmer om en ny punkt ska läggas till i mitten av varje segment i geometrin. Standardvärde är `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | Om JSon datum/tid/datum-tid ska exponeras som sträng. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestämmer om närliggande punkter ska tas bort i varje geometri. Standardvärde är `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestämmer avståndet för [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardvärde är `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Beskrivning på feature-samlingsnivå (för lagerkapning) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | kontrollera översättning av geometrier: ja - omslut geometrier med typen GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | En tolerans att använda för att linjärisera kurvgeometrier. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på M-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Namn på feature-samlingsnivå (för lagerkapning) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | Hämtar eller anger en sträng som används för att separera komponenter i nästlade attribut. Standard är "_". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Avgör om avgränsningsrutor ('bbox') ska läsas som attribut med namn 'bbox_0', 'bbox_1' osv. Standardvärdet är `false`. Strängen [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) används i bbox_0, bbox_1,.. namn. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestämmer om punkter som ligger på samma segment ska tas bort i varje geometri. Standardvärde är `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestämmer avståndet för [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardvärde är `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestämmer om geometrier ska valideras när de läggs till i lagret. Om den är satt till `true` anropas [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) för varje geometri när den läggs till i lagret, och om valideringen misslyckas ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) är `false`), kastas [`GisException`](../../aspose.gis/gisexception/). |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | Avgör om GeoJSON-objekt ska inkludera information om koordinatområdet för deras geometrier. Om satt till `true` genereras en medlem "bbox" för varje geometri (ej null) när den läggs till lagret. Standardvärdet är `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestämmer om omvandling av polygon eller multipolygon till linestring är tillåten. Standardvärde är `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Om odefinierade attribut ska skrivas genom att lägga till värdet 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på X- och Y-koordinater när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | En [`PrecisionModel`](../../aspose.gis/precisionmodel/) som kommer att tillämpas på Z-koordinaten när geometrier läggs till i [`VectorLayer`](../../aspose.gis/vectorlayer/) eller när de läses från [`VectorLayer`](../../aspose.gis/vectorlayer/). Standardvärdet är [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Se även

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)


