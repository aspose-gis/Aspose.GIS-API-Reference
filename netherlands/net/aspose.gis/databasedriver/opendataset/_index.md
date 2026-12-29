---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "DatabaseDriver‑methode. Opent de dataset."
type: docs
weight: 10
url: /nl/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Opent de dataset.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| verbinding | IDbConnection | Verbonden met de database. |

### Retourwaarde

Een instantie van [`Dataset`](../../dataset/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | De verbinding is `null`. |
| [GisException](../../gisexception/) | Fout bij het lezen van de dataset. |
| IOException | Er is een I/O-fout opgetreden. |

### Zie ook

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


