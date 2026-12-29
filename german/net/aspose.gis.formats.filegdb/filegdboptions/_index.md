---
title: "Klasse FileGdbOptions"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Formats.FileGdb.FileGdbOptions‑Klasse. Treiberspezifische Optionen für das FileGDB‑Format"
type: docs
weight: 1860
url: /de/net/aspose.gis.formats.filegdb/filegdboptions/
---
## FileGdbOptions class

Treiber-spezifische Optionen für das FileGDB‑Format.

```csharp
public sealed class FileGdbOptions : DriverOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [FileGdbOptions](filegdboptions/)() | Neue Instanz erstellen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Bestimmt, ob ein nicht geschlossener LinearRing in jeder Geometrie geschlossen wird. Standardwert ist `false`. |
| [CoordinatePrecisionGrid](../../aspose.gis.formats.filegdb/filegdboptions/coordinateprecisiongrid/) { get; set; } | Ein Koordinaten‑Präzisionsraster, das im neuen Layer verwendet wird. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Bestimmt, ob ein neuer Punkt in der Mitte jedes Segments der Geometrie hinzugefügt wird. Standardwert ist `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Bestimmt, ob nahe Punkte in jeder Geometrie gelöscht werden. Standardwert ist `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Bestimmt den Abstand für [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Standardwert ist `0`. |
| [EnsureValidCoordinatesRange](../../aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/) { get; set; } | Ob Koordinaten im gültigen Bereich liegen sollen. |
| [ExpectedGeometryType](../../aspose.gis.formats.filegdb/filegdboptions/expectedgeometrytype/) { get; set; } | Erwarteter Geometrietyp für den Layer. Wenn diese Option gesetzt ist, erlauben wir das Hinzufügen nur von Geometrien dieses Typs. |
| [GeometryFieldName](../../aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/) { get; set; } | Name des Geometriefeldes. |
| [HasM](../../aspose.gis.formats.filegdb/filegdboptions/hasm/) { get; set; } | Können Geometrien des Layers eine 'm'-Koordinate besitzen. Standardmäßig ist true. |
| [HasZ](../../aspose.gis.formats.filegdb/filegdboptions/hasz/) { get; set; } | Können Geometrien des Layers eine 'z'-Koordinate besitzen. Standardmäßig ist true. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Ein Toleranzwert, der zur Lineariserung von Kurvengeometrien verwendet wird. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die M‑Koordinate angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [MTolerance](../../aspose.gis.formats.filegdb/filegdboptions/mtolerance/) { get; set; } | M‑Einrast‑Toleranz. |
| [ObjectIdFieldName](../../aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/) { get; set; } | Name des Objekt‑ID‑Feldes. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Bestimmt, ob Punkte, die auf demselben Segment jeder Geometrie liegen, gelöscht werden. Standardwert ist `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Bestimmt den Abstand für [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Standardwert ist `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Bestimmt, ob Geometrien validiert werden sollen, wenn sie zur Ebene hinzugefügt werden. Wenn auf `true` gesetzt, wird für jede Geometrie, die zur Ebene hinzugefügt wird, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) aufgerufen, und wenn die Validierung fehlschlägt ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) ist `false`), wird [`GisException`](../../aspose.gis/gisexception/) ausgelöst. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Bestimmt, ob die Umwandlung von Polygon oder Multipolygon in einen Linestring erlaubt ist. Standardwert ist `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die X‑ und Y‑Koordinaten angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [XYTolerance](../../aspose.gis.formats.filegdb/filegdboptions/xytolerance/) { get; set; } | X‑ und Y‑Einrast‑Toleranz. |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Ein [`PrecisionModel`](../../aspose.gis/precisionmodel/), das auf die Z‑Koordinate angewendet wird, wenn Geometrien zum [`VectorLayer`](../../aspose.gis/vectorlayer/) hinzugefügt werden oder wenn sie aus dem [`VectorLayer`](../../aspose.gis/vectorlayer/) gelesen werden. Der Standardwert ist [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZTolerance](../../aspose.gis.formats.filegdb/filegdboptions/ztolerance/) { get; set; } | Z‑Einrast‑Toleranz. |

### Siehe auch

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


