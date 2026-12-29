---
title: "Интерфейс IDatabaseEditableDataSource"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Formats.Database.DataEditing.IDatabaseEditableDataSource интерфейс. Объект, реализующий этот интерфейс, имеет возможность принимать слой с возможностью отслеживать изменения и сохранять их в базе данных"
type: docs
weight: 1720
url: /ru/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/
---
## IDatabaseEditableDataSource interface

Объект, реализующий этот интерфейс, имеет возможность принимать слой с возможностью отслеживать изменения и сохранять их в базе данных.

```csharp
public interface IDatabaseEditableDataSource : IDatabaseDataSource
```

## Методы

| Имя | Описание |
| --- | --- |
| [SubmitChangesAsync](../../aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/)(VectorLayer, DbConnection, DbTransaction) | Позволяет сохранять накопленные изменения в базе данных. |

## Примечания

Чтобы получить отслеживаемый слой, необходимо вызвать [`AsTrackableForChanges`](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/) при настройке источника данных, а затем получить слой с помощью [`ReadAsync`](../../aspose.gis.formats.database/idatabasedatasource/readasync/).

### См. также

* interface [IDatabaseDataSource](../../aspose.gis.formats.database/idatabasedatasource/)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../aspose.gis.formats.database.dataediting/)
* assembly [Aspose.GIS](../../)


