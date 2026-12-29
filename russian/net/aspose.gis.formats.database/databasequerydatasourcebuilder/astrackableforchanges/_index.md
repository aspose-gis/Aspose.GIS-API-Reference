---
title: "DatabaseQueryDataSourceBuilder.AsTrackableForChanges"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод DatabaseQueryDataSourceBuilder. Настройте результирующий слой для отслеживания изменений и создайте источник данных для синхронизации внесённых изменений"
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/
---
## DatabaseQueryDataSourceBuilder.AsTrackableForChanges method

Настройте результирующий слой для отслеживания изменений и создайте источник данных для синхронизации внесённых изменений.

```csharp
public DatabaseEditableDataSourceBuilder AsTrackableForChanges(string tableName, 
    string identityAttribute, bool overwriteSameKey = false, string dbFunc = "ST_GeomFromWKB")
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| tableName | String | Имя таблицы, в которой будут вноситься изменения. |
| identityAttribute | String | Атрибут объекта, который будет рассматриваться как уникальный идентификатор объекта. |
| overwriteSameKey | Булево | Если этот флаг установлен в true, то вновь добавленные объекты с уникальным идентификатором, совпадающим с уже существующим в слое, будут перезаписаны, а данные будут считаться обновлёнными, если обнаружены различия. |
| dbFunc | String | Функция, которая будет передана в SQL‑запрос для преобразования бинарных данных в географическое представление данных текущей базы. |

### Возвращаемое значение

[`DatabaseEditableDataSourceBuilder`](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)

### См. также

* class [DatabaseEditableDataSourceBuilder](../../../aspose.gis.formats.database.dataediting/databaseeditabledatasourcebuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


