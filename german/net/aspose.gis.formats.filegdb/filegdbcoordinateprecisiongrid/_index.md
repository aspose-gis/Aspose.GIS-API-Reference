---
title: "Klasse FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid Klasse. Ein Koordinatenpräzisionsraster innerhalb einer FileGDB-Ebene"
type: docs
weight: 1840
url: /de/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Ein Koordinaten‑Präzisionsraster innerhalb einer FileGDB‑Ebene.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Liest oder setzt den Ursprung der M‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Liest oder setzt die Skalierung der M‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Liest oder setzt den Ursprung der X‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Liest oder setzt die Skalierung der X‑ und Y‑Koordinaten. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Liest oder setzt den Ursprung der Y‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Liest oder setzt den Ursprung der Z‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Liest oder setzt die Skalierung der Z‑Koordinate. Wenn auf `null` gesetzt, wird der Standardwert verwendet. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Erstellt ein neues `FileGdbCoordinatePrecisionGrid`, sodass alle Werte innerhalb eines Rechtecks darstellbar sind. |

## Bemerkungen

Das Koordinaten‑Präzisionsraster definiert den gültigen Wertebereich und die Auflösung der Koordinaten in einem FileGDB‑Layer. Der Ursprung definiert den Pfad zum Koordinaten‑Präzisionsraster im Raum. Die Skalierung definiert die Auflösung (je größer die Skalierung, desto präziser werden Werte geschrieben). Das Präzisionsraster gibt den gültigen Wertebereich für Koordinaten an:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Jede Koordinate im [`VectorLayer`](../../aspose.gis/vectorlayer/) muss innerhalb dieses Bereichs liegen. Koordinaten, die außerhalb des Bereichs liegen, können später Lese‑Fehler verursachen und von ArcGIS falsch verarbeitet werden. Wenn Sie keine Eigenschaften angeben (lassen Sie sie `null`), werden die Standardwerte verwendet. Die Standardwerte hängen vom [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) des [`VectorLayer`](../../aspose.gis/vectorlayer/) ab. Für geografische [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) gelten folgende Standardwerte:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Für projizierte [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) gelten folgende Standardwerte:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

wobei `XYTolerance`, `ZTolerance` und `MTolerance` Werte aus [`FileGdbOptions`](../filegdboptions/) sind.

### Siehe auch

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


