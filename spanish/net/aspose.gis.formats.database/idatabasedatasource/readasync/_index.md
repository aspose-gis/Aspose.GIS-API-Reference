---
title: "IDatabaseDataSource.ReadAsync"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IDatabaseDataSource. Método para leer datos geoespaciales"
type: docs
weight: 10
url: /es/net/aspose.gis.formats.database/idatabasedatasource/readasync/
---
## ReadAsync(DbConnection, IDictionary&lt;string, object&gt;) {#readasync}

Método para leer datos geoespaciales.

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conexión | DbConnection | Objeto Connection. |
| sqlParametrs | IDictionary`2 | Conjunto de parámetros SQL |

### Valor devuelto

Devuelve una única instancia de InMemoryLayer envuelta en ReadVectorWrapper para realizar transformaciones geométricas adicionales bajo demanda.

## Observaciones

La conexión debe estar configurada y en estado abierto.

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)

---

## ReadAsync(DbConnection, DbTransaction, IDictionary&lt;string, object&gt;) {#readasync_1}

Método para leer datos geoespaciales dentro de una transacción..

```csharp
public Task<VectorLayer> ReadAsync(DbConnection connection, DbTransaction transaction, 
    IDictionary<string, object> sqlParametrs = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conexión | DbConnection | Objeto Connection. |
| transacción | DbTransaction | Transacción actual. |
| sqlParametrs | IDictionary`2 | Conjunto de parámetros SQL |

### Valor devuelto

Devuelve una única instancia de InMemoryLayer envuelta en ReadVectorWrapper para realizar transformaciones geométricas adicionales bajo demanda.

## Observaciones

La conexión debe estar configurada y en estado abierto.

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseDataSource](../)
* namespace [Aspose.Gis.Formats.Database](../../idatabasedatasource/)
* assembly [Aspose.GIS](../../../)


