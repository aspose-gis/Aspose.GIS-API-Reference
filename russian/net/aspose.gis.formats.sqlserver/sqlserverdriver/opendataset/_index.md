---
title: "SqlServerDriver.OpenDataset"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод SqlServerDriver. Открывает набор данных"
type: docs
weight: 10
url: /ru/net/aspose.gis.formats.sqlserver/sqlserverdriver/opendataset/
---
## SqlServerDriver.OpenDataset method

Открывает набор данных.

```csharp
public override Dataset OpenDataset(IDbConnection connection)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| соединение | IDbConnection | Открыто соединение с базой данных. |

### Возвращаемое значение

Экземпляр [`Dataset`](../../../aspose.gis/dataset/).

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Соединение равно `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Ошибка чтения набора данных. |
| IOException | Произошла ошибка ввода/вывода. |

### См. также

* class [Dataset](../../../aspose.gis/dataset/)
* class [SqlServerDriver](../)
* namespace [Aspose.Gis.Formats.SqlServer](../../sqlserverdriver/)
* assembly [Aspose.GIS](../../../)


