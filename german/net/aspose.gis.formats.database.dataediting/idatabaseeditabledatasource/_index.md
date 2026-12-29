---
title: "Schnittstelle IDatabaseEditableDataSource"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource Schnittstelle. Das Objekt, das diese Schnittstelle implementiert, hat die Fähigkeit, eine Ebene zu akzeptieren, die Änderungen verfolgen kann, und diese in der Datenbank zu speichern."
type: docs
weight: 1720
url: /de/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Das Objekt, das dieses Interface implementiert, hat die Fähigkeit, eine Ebene zu akzeptieren, Änderungen zu verfolgen und sie in der Datenbank zu speichern.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Methoden

| Name | Beschreibung |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Ermöglicht das Speichern angesammelter Änderungen in der Datenbank. |

## Bemerkungen

Um eine nachverfolgbare Ebene zu erhalten, muss die [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) beim Konfigurieren der Datenquelle aufgerufen werden und anschließend die Ebene über [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/) abgerufen werden.

### Siehe auch

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


