---
title: "Dataset.OpenLayerAt"
second_title: "Aspose.GIS för .NET API-referens"
description: "Dataset-metod. Öppnar lagret på angivet index för läsning"
type: docs
weight: 140
url: /sv/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Öppnar lagret på angivet index för läsning.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | Int32 | Index för lagret som ska öppnas. |
| alternativ | DriverOptions | Öppningsalternativ. |

### Returvärde

Lagret öppnat för läsning.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för detta dataset. |
| ArgumentOutOfRangeException | Indexet är utanför intervallet |
| ArgumentException | Options-objektet har en felaktig typ för detta dataset. |
| [GisException](../../gisexception/) | Fel vid läsning av funktionen från lagret. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


