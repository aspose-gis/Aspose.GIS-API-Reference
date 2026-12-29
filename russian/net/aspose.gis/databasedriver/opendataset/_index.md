---
title: "DatabaseDriver.OpenDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод DatabaseDriver. Открывает набор данных."
type: docs
weight: 10
url: /ru/net/aspose.gis/databasedriver/opendataset/
---
## DatabaseDriver.OpenDataset method

Открывает набор данных.

```csharp
public abstract Dataset OpenDataset(IDbConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| соединение | IDbConnection | Открыто соединение с базой данных. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Соединение равно `null`. |
| [GisException](../../gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [Dataset](../../dataset/)
* class [DatabaseDriver](../)
* namespace [Aspose.Gis](../../databasedriver/)
* assembly [Aspose.GIS](../../../)


