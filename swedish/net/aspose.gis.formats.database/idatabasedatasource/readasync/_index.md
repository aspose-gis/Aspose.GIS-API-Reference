---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS för .NET API-referens"
description: "IDatabaseDataSource metod. Metod för att läsa geografiska data"
type: docs
weight: 10
url: /sv/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Metod för att läsa geografiska data.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| anslutning | DbConnection | Anslutningsobjekt. |
| sqlParametrs | IDictionary`2 | Uppsättning av SQL-parametrar |

### Returvärde

Returnerar en enda instans av InMemoryLayer omsluten av ReadVectorWrapper för att utföra ytterligare geometritransformationer på begäran.

## Anmärkningar

Anslutningen måste vara konfigurerad och i öppet tillstånd.

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Metod för att läsa geografiska data inom en transaktion..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| anslutning | DbConnection | Anslutningsobjekt. |
| transaktion | DbTransaction | Aktuell transaktion. |
| sqlParametrs | IDictionary`2 | Uppsättning av SQL-parametrar |

### Returvärde

Returnerar en enda instans av InMemoryLayer omsluten av ReadVectorWrapper för att utföra ytterligare geometritransformationer på begäran.

## Anmärkningar

Anslutningen måste vara konfigurerad och i öppet tillstånd.

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


