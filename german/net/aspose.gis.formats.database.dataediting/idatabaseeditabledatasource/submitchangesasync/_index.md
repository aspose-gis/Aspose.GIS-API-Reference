---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "IDatabaseEditableDataSource-Methode. Ermöglicht das Speichern angesammelter Änderungen in der Datenbank"
type: docs
weight: 10
url: /de/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Ermöglicht das Speichern angesammelter Änderungen in der Datenbank.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ebene | VectorLayer | Eine Schicht mit der Fähigkeit, Änderungen zu verfolgen. |
| Verbindung | DbConnection | Eine offene Verbindung zur Datenbank. |
| Transaktion | DbTransaction | Transaction |

### Rückgabewert

Task

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| InvalidOperationException |  |

## Bemerkungen

Falls die Schicht nicht die Fähigkeit hat, Änderungen zu verfolgen, wird eine InvalidOperationException ausgelöst. Wenn die Verbindung nicht geöffnet ist, wird die InvalidOperationException ausgelöst.

### Siehe auch

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


