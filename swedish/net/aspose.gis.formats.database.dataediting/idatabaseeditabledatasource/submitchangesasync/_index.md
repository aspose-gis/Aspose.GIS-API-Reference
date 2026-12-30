---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS för .NET API-referens"
description: "IDatabaseEditableDataSource-metod. Gör det möjligt att spara ackumulerade ändringar till databasen"
type: docs
weight: 10
url: /sv/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Gör det möjligt att spara samlade ändringar till databasen.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| lager | VectorLayer | Ett lager med förmågan att spåra ändringar. |
| anslutning | DbConnection | En öppen anslutning till databasen. |
| transaktion | DbTransaction | Transaction |

### Returvärde

Task

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException |  |

## Anmärkningar

Om lagret inte har förmågan att spåra ändringar kommer ett undantag InvalidOperationException att kastas. Om anslutningen inte är öppen kommer undantaget InvalidOperationException att kastas.

### Se även

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


