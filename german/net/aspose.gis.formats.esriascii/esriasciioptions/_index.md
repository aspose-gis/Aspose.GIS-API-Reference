---
title: "Klasse EsriAsciiOptions"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Formats.EsriAscii.EsriAsciiOptions Klasse. Treiberspezifische Optionen für das EsriAscii-Format."
type: docs
weight: 1810
url: /de/net/aspose.gis.formats.esriascii/esriasciioptions/
---
## EsriAsciiOptions class

Treiber-spezifische Optionen für das EsriAscii-Format.

```csharp
public class EsriAsciiOptions : RasterDriverOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [EsriAsciiOptions](esriasciioptions/)() | Neue Instanz erstellen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestimmt, ob ein nicht geschlossener LinearRing in jeder Geometrie geschlossen wird. Standardwert ist `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestimmt, ob ein neuer Punkt in der Mitte jedes Segments der Geometrie hinzugefügt wird. Standardwert ist `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestimmt, ob nahe Punkte in jeder Geometrie gelöscht werden. Standardwert ist `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestimmt den Abstand für [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardwert ist `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Ein Toleranzwert, der zur Lineariserung von Kurvengeometrien verwendet wird. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die M‑Koordinate angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestimmt, ob Punkte, die auf demselben Segment jeder Geometrie liegen, gelöscht werden. Standardwert ist `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestimmt den Abstand für [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardwert ist `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestimmt, ob Geometrien validiert werden sollen, wenn sie zur Ebene hinzugefügt werden. Wenn auf `true` gesetzt, wird für jede Geometrie, die zur Ebene hinzugefügt wird, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aufgerufen, und wenn die Validierung fehlschlägt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) ist `false`), wird [`GisException`](../../aspose.gis/gisexception/) ausgelöst. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestimmt, ob die Umwandlung von Polygon oder Multipolygon in einen Linestring erlaubt ist. Standardwert ist `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die X‑ und Y‑Koordinaten angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die Z‑Koordinate angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Siehe auch

* class [RasterDriverOptions](../../aspose.gis/rasterdriveroptions/)
* namespace [Aspose.Gis.Formats.EsriAscii](../../aspose.gis.formats.esriascii/)
* assembly [Aspose.GIS](../../)


