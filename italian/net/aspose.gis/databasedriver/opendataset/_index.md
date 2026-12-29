---
title: "DatabaseDriver.OpenDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo DatabaseDriver. Apre il dataset."
type: docs
weight: 10
url: /it/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Apre il dataset.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connessione | IDbConnection | Connessione aperta al database. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | La connessione è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


