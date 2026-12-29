---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "FileGdbCoordinatePrecisionGrid proprietà. Ottiene o imposta la scala delle coordinate X e Y. Se impostata a null viene usato il valore predefinito."
type: docs
weight: 60
url: /it/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Ottiene o imposta la scala delle coordinate X e Y. Se impostato a `null` viene utilizzato il valore predefinito.

```csharp
public double? XYScale { get; set; }
```

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | L'argomento non è positivo. |

## Osservazioni

Il valore predefinito è `1e9` per [`VectorLayer`](../../../aspose.gis/vectorlayer/) con [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) geografico e `XYScale = 1 / XYTolerance * 10` per [`VectorLayer`](../../../aspose.gis/vectorlayer/) con [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) proiettato.

### Vedi anche

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)


