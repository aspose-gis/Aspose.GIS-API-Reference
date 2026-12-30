---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS för .NET API-referens"
description: "DatabaseDriver metod. Öppnar datasetet."
type: docs
weight: 10
url: /sv/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Öppnar datasetet.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| anslutning | IDbConnection | Öppnad anslutning till databasen. |

### Returvärde

En instans av [`Dataset`](../../dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Anslutningen är `null`. |
| [GisException](../../gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


