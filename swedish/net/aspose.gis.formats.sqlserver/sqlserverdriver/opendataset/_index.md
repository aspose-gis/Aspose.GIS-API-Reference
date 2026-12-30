---
title: "SqlServerDriver.OpenDataset"
second_title: "Aspose.GIS för .NET API-referens"
description: "SqlServerDriver-metod. Öppnar datasetet"
type: docs
weight: 10
url: /sv/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Öppnar datasetet.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| anslutning | IDbConnection | Öppnad anslutning till databasen. |

### Returvärde

En instans av [`Dataset`](../../../aspose.gis/dataset/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Anslutningen är `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fel vid läsning av datasetet. |
| IOException | Ett I/O‑fel inträffade. |

### Se även

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


