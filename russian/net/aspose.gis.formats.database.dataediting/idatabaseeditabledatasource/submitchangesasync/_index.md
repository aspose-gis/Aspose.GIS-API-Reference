---
title: "IDatabaseEditableDataSource.SubmitChangesAsync"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод IDatabaseEditableDataSource. Позволяет сохранить накопленные изменения в базе данных"
type: docs
weight: 10
url: /ru/net/aspose.gis.formats.database.dataediting/idatabaseeditabledatasource/submitchangesasync/
---
## IDatabaseEditableDataSource.SubmitChangesAsync method

Позволяет сохранять накопленные изменения в базе данных.

```csharp
public Task SubmitChangesAsync(VectorLayer layer, DbConnection connection, 
    DbTransaction transaction)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| слой | VectorLayer | Слой с возможностью отслеживания изменений. |
| соединение | DbConnection | Открытое соединение с базой данных. |
| транзакция | DbTransaction | Транзакция |

### Возвращаемое значение

Задача

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException |  |

## Примечания

Если у слоя нет возможности отслеживать изменения, будет выброшено исключение InvalidOperationException. Если соединение не открыто, будет выброшено исключение InvalidOperationException.

### См. также

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* interface [IDatabaseEditableDataSource](../)
* namespace [Aspose.Gis.Formats.Database.DataEditing](../../idatabaseeditabledatasource/)
* assembly [Aspose.GIS](../../../)


