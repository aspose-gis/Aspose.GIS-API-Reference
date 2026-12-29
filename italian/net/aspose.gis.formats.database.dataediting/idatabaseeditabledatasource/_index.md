---
title: "Interfaccia IDatabaseEditableDataSource"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Interfaccia Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource. L'oggetto che implementa questa interfaccia ha la capacità di accettare un layer con la possibilità di tracciare le modifiche e salvarle nel database."
type: docs
weight: 1720
url: /it/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

L'oggetto che implementa questa interfaccia ha la capacità di accettare un layer con la possibilità di tracciare le modifiche e salvarle nel database.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Metodi

| Nome | Descrizione |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Consente di salvare le modifiche accumulate nel database. |

## Osservazioni

Per ottenere un layer tracciabile, è necessario chiamare [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) durante la configurazione dell'origine dati e quindi recuperare il layer tramite [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Vedi anche

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


