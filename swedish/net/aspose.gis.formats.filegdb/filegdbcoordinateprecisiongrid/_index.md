---
title: "Klass FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid-klass. Ett koordinatprecisionnät i ett FileGDB-lager"
type: docs
weight: 1840
url: /sv/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Ett koordinatprecisionrutnät inuti ett FileGDB-lager.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Standardkonstruktören. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Hämtar eller anger ursprunget för M-koordinaten. Om den är satt till `null` används standardvärdet. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Hämtar eller anger skalan för M-koordinaten. Om den är satt till `null` används standardvärdet. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Hämtar eller anger ursprunget för X-koordinaten. Om den sätts till `null` används standardvärdet. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Hämtar eller anger skalan för X- och Y-koordinaterna. Om den sätts till `null` används standardvärdet. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Hämtar eller anger ursprunget för Y-koordinaten. Om den sätts till `null` används standardvärdet. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Hämtar eller anger ursprunget för Z-koordinaten. Om den sätts till `null` används standardvärdet. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Hämtar eller anger skalan för Z-koordinaten. Om den sätts till `null` används standardvärdet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Skapar en ny `FileGdbCoordinatePrecisionGrid` så att alla värden inom en rektangel kan representeras. |

## Anmärkningar

Koordinatprecisionsgallret definierar det giltiga området och upplösningen för koordinater i ett FileGDB-lager. Ursprung definierar sökvägen till koordinatprecisionsgallret i rymden. Skala definierar upplösningen (ju större skala, desto mer precisa värden skrivs). Precisionsgallret specificerar det giltiga värdeintervallet för koordinater:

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

Varje koordinat i [`VectorLayer`](../../aspose.gis/vectorlayer/) måste ligga inom detta intervall. Koordinater som ligger utanför intervallet kan orsaka läsfel senare och kommer att behandlas felaktigt av ArcGIS. Om du inte anger några egenskaper (lämna dem `null`) kommer standardvärdena att användas. Standardvärdena beror på [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) för [`VectorLayer`](../../aspose.gis/vectorlayer/). För geografiska [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) är standardvärdena:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

För projicerade [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) är standardvärdena:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

där `XYTolerance`, `ZTolerance` och `MTolerance` är värden från [`FileGdbOptions`](../filegdboptions/).

### Se även

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


