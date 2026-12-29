---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IDatabaseDataSource Methode. Methode zum Lesen von räumlichen Daten"
type: docs
weight: 10
url: /de/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Methode zum Lesen von Geodaten.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Verbindung | DbConnection | Verbindungsobjekt. |
| sqlParametrs | IDictionary`2 | Menge von SQL-Parametern |

### Rückgabewert

Gibt eine einzelne Instanz von InMemoryLayer zurück, die in ReadVectorWrapper eingebettet ist, um bei Bedarf zusätzliche Geometrie-Transformationen durchzuführen.

## Bemerkungen

Die Verbindung muss konfiguriert sein und im offenen Zustand.

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Methode zum Lesen von Geodaten innerhalb einer Transaktion..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Verbindung | DbConnection | Verbindungsobjekt. |
| Transaktion | DbTransaction | Aktuelle Transaktion. |
| sqlParametrs | IDictionary`2 | Menge von SQL-Parametern |

### Rückgabewert

Gibt eine einzelne Instanz von InMemoryLayer zurück, die in ReadVectorWrapper eingebettet ist, um bei Bedarf zusätzliche Geometrie-Transformationen durchzuführen.

## Bemerkungen

Die Verbindung muss konfiguriert sein und im offenen Zustand.

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


