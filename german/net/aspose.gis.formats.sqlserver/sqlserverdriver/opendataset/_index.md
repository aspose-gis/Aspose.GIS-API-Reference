---
title: "SqlServerDriver.OpenDataset"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SqlServerDriver-Methode. Öffnet den Datensatz."
type: docs
weight: 10
url: /de/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Öffnet den Datensatz.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Verbindung | IDbConnection | Verbindung zur Datenbank geöffnet. |

### Rückgabewert

Eine Instanz von [`Dataset`](../../../aspose.gis/dataset/).

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Die Verbindung ist `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Fehler beim Lesen des Datensatzes. |
| IOException | Ein I/O-Fehler ist aufgetreten. |

### Siehe auch

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


