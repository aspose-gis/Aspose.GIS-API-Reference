---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IDatabaseEditableDataSource. Consente di salvare le modifiche accumulate nel database"
type: docs
weight: 10
url: /it/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Consente di salvare le modifiche accumulate nel database.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| livello | VectorLayer | Uno strato con la capacità di tenere traccia delle modifiche. |
| connessione | DbConnection | Una connessione aperta al database. |
| transazione | DbTransaction | Transaction |

### Valore di ritorno

Task

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException |  |

## Osservazioni

Nel caso in cui lo strato non abbia la capacità di tenere traccia delle modifiche, verrà generata l'eccezione InvalidOperationException. Se la connessione non è aperta, verrà generata l'eccezione InvalidOperationException.

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


