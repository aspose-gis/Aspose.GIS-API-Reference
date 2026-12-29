---
title: "Klasse FileGdbCoordinatePrecisionGrid"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid klasse. Een coördinatenprecisie‑raster binnen een FileGDB‑laag"
type: docs
weight: 1840
url: /nl/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Een coördinatenprecisie-raster binnen een FileGDB-laag.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | De standaardconstructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Geeft de oorsprong van de M‑coördinaat terug of stelt deze in. Als deze op `null` wordt gezet, wordt de standaardwaarde gebruikt. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Geeft de schaal van de M‑coördinaat terug of stelt deze in. Als deze op `null` wordt gezet, wordt de standaardwaarde gebruikt. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Haalt of stelt de oorsprong van de X-coördinaat in. Als ingesteld op `null` wordt de standaardwaarde gebruikt. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Haalt of stelt de schaal van X- en Y-coördinaten in. Als ingesteld op `null` wordt de standaardwaarde gebruikt. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Haalt of stelt de oorsprong van de Y-coördinaat in. Als ingesteld op `null` wordt de standaardwaarde gebruikt. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Haalt of stelt de oorsprong van de Z-coördinaat in. Als ingesteld op `null` wordt de standaardwaarde gebruikt. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Haalt of stelt de schaal van de Z-coördinaat in. Als ingesteld op `null` wordt de standaardwaarde gebruikt. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Maakt een nieuwe `FileGdbCoordinatePrecisionGrid` aan zodat alle waarden binnen een rechthoek representabel zijn. |

## Opmerkingen

Het coördinatenprecisie‑raster definieert het geldige domein en de resolutie van coördinaten in een FileGDB‑laag. Oorsprong definieert het pad naar het coördinatenprecisie‑raster in de ruimte. Schaal definieert de resolutie (hoe groter de schaal, hoe preciezer de waarden worden geschreven). Het precisieraster specificeert het geldige bereik van waarden voor coördinaten:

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

Elke coördinaat in de [`VectorLayer`](../../aspose.gis/vectorlayer/) moet binnen dit bereik vallen. Coördinaten die buiten het bereik liggen, kunnen later leesfouten veroorzaken en onjuist door ArcGIS worden verwerkt. Als u geen eigenschappen opgeeft (houd ze `null`), worden de standaardwaarden gebruikt. Standaardwaarden zijn afhankelijk van de [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) van de [`VectorLayer`](../../aspose.gis/vectorlayer/). Voor geografische [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) zijn de standaardwaarden:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Voor geprojecteerde [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) zijn de standaardwaarden:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

waar `XYTolerance`, `ZTolerance` en `MTolerance` waarden zijn uit [`FileGdbOptions`](../filegdboptions/).

### Zie ook

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)


