---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "IDatabaseEditableDataSource-methode. Stelt u in staat om verzamelde wijzigingen op te slaan in de database"
type: docs
weight: 10
url: /nl/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Staat u toe om verzamelde wijzigingen op te slaan in de database.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| laag | VectorLayer | Een laag met de mogelijkheid om wijzigingen bij te houden. |
| verbinding | DbConnection | Een open verbinding met de database. |
| transactie | DbTransaction | Transaction |

### Retourwaarde

Task

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| InvalidOperationException |  |

## Opmerkingen

Als de laag niet de mogelijkheid heeft om wijzigingen bij te houden, wordt een InvalidOperationException gegooid. Als de verbinding niet open is, wordt de InvalidOperationException-exceptie gegooid.

### Zie ook

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


