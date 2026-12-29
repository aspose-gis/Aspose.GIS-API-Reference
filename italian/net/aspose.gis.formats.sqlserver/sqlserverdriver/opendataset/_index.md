---
title: "SqlServerDriver.OpenDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "SqlServerDriver metodo. Apre il dataset"
type: docs
weight: 10
url: /it/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Apre il dataset.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connessione | IDbConnection | Connessione aperta al database. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../../aspose.gis/dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La connessione è `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


