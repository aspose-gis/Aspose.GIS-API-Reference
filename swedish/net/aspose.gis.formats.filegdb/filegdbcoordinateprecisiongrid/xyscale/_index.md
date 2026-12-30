---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS för .NET API-referens"
description: "FileGdbCoordinatePrecisionGrid egenskap. Hämtar eller anger skalan för X- och Y-koordinaterna. Om den är null används standardvärdet."
type: docs
weight: 60
url: /sv/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Hämtar eller anger skalan för X- och Y-koordinaterna. Om den sätts till `null` används standardvärdet.

```csharp
public double? XYScale { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Argumentet är inte positivt. |

## Anmärkningar

Standardvärdet är `1e9` för [`VectorLayer`](../../../aspose.gis/vectorlayer/) med geografiskt [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) och `XYScale = 1 / XYTolerance * 10` för [`VectorLayer`](../../../aspose.gis/vectorlayer/) med projicerat [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Se även

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


