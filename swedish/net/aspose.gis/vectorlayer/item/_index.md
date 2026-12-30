---
title: "VectorLayer.Item"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer egenskap. Hämtar Feature på angivet index"
type: docs
weight: 70
url: /sv/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Hämtar [`Feature`](../../feature/) på angivet index.

```csharp
public virtual Feature this[int index] { get; }
```

| Parameter | Beskrivning |
| --- | --- |
| index | Indexet för feature. |

### Property Value

Den [`Feature`](../../feature/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | kastas om lagret öppnas skriv‑endast. |
| ArgumentOutOfRangeException | Indexet är utanför intervallet. |
| [GisException](../../gisexception/) | Fel vid läsning av objektet från filen. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


