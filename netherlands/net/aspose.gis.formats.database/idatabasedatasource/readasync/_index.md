---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IDatabaseDataSource methode. Methode voor het lezen van geografische gegevens"
type: docs
weight: 10
url: /nl/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Methode voor het lezen van geografische gegevens.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| verbinding | DbConnection | Connection-object. |
| sqlParametrs | IDictionary`2 | Set van SQL-parameters |

### Retourwaarde

Retourneert een enkele instantie van InMemoryLayer verpakt in ReadVectorWrapper om op aanvraag extra geometrische transformaties uit te voeren.

## Opmerkingen

De verbinding moet geconfigureerd zijn en in open status.

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Methode voor het lezen van geografische gegevens binnen een transactie..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| verbinding | DbConnection | Connection-object. |
| transactie | DbTransaction | Huidige transactie. |
| sqlParametrs | IDictionary`2 | Set van SQL-parameters |

### Retourwaarde

Retourneert een enkele instantie van InMemoryLayer verpakt in ReadVectorWrapper om op aanvraag extra geometrische transformaties uit te voeren.

## Opmerkingen

De verbinding moet geconfigureerd zijn en in open status.

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


