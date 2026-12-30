---
title: "Gränssnitt IDatabaseEditableDataSource"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource gränssnitt. Objektet som implementerar detta gränssnitt har förmågan att acceptera ett lager med möjlighet att spåra ändringar och spara dem till databasen"
type: docs
weight: 1720
url: /sv/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Objektet som implementerar detta gränssnitt har möjlighet att acceptera ett lager med förmåga att spåra ändringar och spara dem till databasen.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Gör det möjligt att spara samlade ändringar till databasen. |

## Anmärkningar

För att få ett spårbart lager måste du anropa [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) när du konfigurerar datakällan och sedan hämta lagret via [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### Se även

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


