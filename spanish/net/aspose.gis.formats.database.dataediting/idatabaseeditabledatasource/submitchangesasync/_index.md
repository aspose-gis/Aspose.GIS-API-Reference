---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de IDatabaseEditableDataSource. Permite guardar los cambios acumulados en la base de datos"
type: docs
weight: 10
url: /es/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Le permite guardar los cambios acumulados en la base de datos.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| capa | VectorLayer | Una capa con la capacidad de rastrear cambios. |
| conexión | DbConnection | Una conexión abierta a la base de datos. |
| transacción | DbTransaction | Transaction |

### Valor devuelto

Task

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException |  |

## Observaciones

En caso de que la capa no tenga la capacidad de rastrear cambios, se lanzará una excepción InvalidOperationException. Si la conexión no está abierta, se lanzará la excepción InvalidOperationException.

### Ver también

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


