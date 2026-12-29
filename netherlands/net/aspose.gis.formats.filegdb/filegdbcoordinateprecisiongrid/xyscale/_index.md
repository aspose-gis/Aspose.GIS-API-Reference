---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FileGdbCoordinatePrecisionGrid eigenschap. Haalt de schaal van X- en Y-coördinaten op of stelt deze in. Als deze op null wordt gezet, wordt de standaardwaarde gebruikt"
type: docs
weight: 60
url: /nl/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Haalt of stelt de schaal van X- en Y-coördinaten in. Als ingesteld op `null` wordt de standaardwaarde gebruikt.

```csharp
public double? XYScale { get; set; }
```

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Argument is niet positief. |

## Opmerkingen

Standaardwaarde is `1e9` voor [`VectorLayer`](../../../aspose.gis/vectorlayer/) met geografisch [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) en `XYScale = 1 / XYTolerance * 10` voor [`VectorLayer`](../../../aspose.gis/vectorlayer/) met geprojecteerd [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Zie ook

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


