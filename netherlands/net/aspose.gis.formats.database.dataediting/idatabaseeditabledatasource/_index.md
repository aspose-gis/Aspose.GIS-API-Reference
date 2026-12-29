---
title: "Interface IDatabaseEditableDataSource"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource interface. Het object dat deze interface implementeert heeft de mogelijkheid om een laag te accepteren met de mogelijkheid om wijzigingen bij te houden en deze op te slaan in de database."
type: docs
weight: 1720
url: /nl/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Het object dat deze interface implementeert, heeft de mogelijkheid om een laag te accepteren met de mogelijkheid om wijzigingen bij te houden en deze op te slaan in de database.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Staat u toe om verzamelde wijzigingen op te slaan in de database. |

## Opmerkingen

Om een traceerbare laag te krijgen, moet u de [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) aanroepen bij het configureren van de gegevensbron en vervolgens de laag ophalen via [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Zie ook

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


