---
title: "Интерфейс IFromDefinitionDataSource"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Formats.Database.FromDefinition.IFromDefinitionDataSource интерфейс. Обеспечивает возможность чтения геопространственных данных из базы данных через LINQ и их обновления."
type: docs
weight: 1770
url: /ru/net/aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/
---
## IFromDefinitionDataSource interface

Обеспечивает возможность чтения геопространственных данных из базы через LINQ и их обновления.

```csharp
public interface IFromDefinitionDataSource
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Layer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/layer/) { get; } | Свойство, возвращающее объект, реализующий IQueryable, позволяющий выполнять LINQ‑запросы к базе данных. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetEmptyLayer](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/getemptylayer/)() | Позволяет создать пустой слой. Это может быть полезно при простом добавлении новой записи в базу данных. Но позже слой можно использовать для редактирования только что добавленных записей. |
| [SubmitChangesAsync](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/submitchangesasync/)() | Позволяет сохранить изменения, накопленные в последнем извлечённом слое. |
| [UseConnection](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/useconnection/)(DbConnection) | Обязательная конфигурация, текущее соединение. |
| [UseTransaction](../../aspose.gis.formats.database.fromdefinition/ifromdefinitiondatasource/usetransaction/)(DbTransaction) | Не обязательный параметр, на случай если необходимо выполнить набор операций в рамках транзакции. |

### См. также

* namespace [Aspose.Gis.Formats.Database.FromDefinition](../../aspose.gis.formats.database.fromdefinition/)
* assembly [Aspose.GIS](../../)


