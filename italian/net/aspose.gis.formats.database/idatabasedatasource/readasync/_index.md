---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IDatabaseDataSource. Metodo per la lettura di dati geospaziali"
type: docs
weight: 10
url: /it/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Metodo per leggere dati geospaziali.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connessione | DbConnection | Oggetto Connection. |
| sqlParametrs | IDictionary`2 | Insieme di parametri SQL |

### Valore di ritorno

Restituisce un'unica istanza di InMemoryLayer avvolta in ReadVectorWrapper per eseguire trasformazioni geometriche aggiuntive su richiesta.

## Osservazioni

La connessione deve essere configurata e in stato aperto.

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Metodo per leggere dati geospaziali all'interno di una transazione..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| connessione | DbConnection | Oggetto Connection. |
| transazione | DbTransaction | Transazione corrente. |
| sqlParametrs | IDictionary`2 | Insieme di parametri SQL |

### Valore di ritorno

Restituisce un'unica istanza di InMemoryLayer avvolta in ReadVectorWrapper per eseguire trasformazioni geometriche aggiuntive su richiesta.

## Osservazioni

La connessione deve essere configurata e in stato aperto.

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


