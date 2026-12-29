---
title: "DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод DatabaseQueryDataSourceBuilder. Позволяет настроить источник данных для использования сторонних данных системы пространственных ссылок, обходя предустановленные данные в библиотеке Aspose.GIS"
type: docs
weight: 60
url: /ru/net/aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/
---
## DatabaseQueryDataSourceBuilder.UseExternalSrsFromQuery method

Позволяет настроить источник данных для использования сторонних данных системы координат, обходя предустановленные данные в библиотеке Aspose.GIS.

```csharp
public DatabaseExternalSrsSettingsBuilder UseExternalSrsFromQuery(string srsQuery)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| srsQuery | String | Запрос для получения информации о дополнительных системах координат, используемых в основном запросе для получения объектов. |

### Возвращаемое значение

[`DatabaseExternalSrsSettingsBuilder`](../../databaseexternalsrssettingsbuilder/)

## Примечания

Важно знать, что в случае отсутствия в списке систем пространственных ссылок, извлечённых заранее из базы данных, но используемых в основном запросе, библиотека попытается использовать встроенную srs. Пример запроса: SELECT auth_srid, srtext FROM spatial_ref_sys WHERE srid = 4284

### См. также

* class [DatabaseExternalSrsSettingsBuilder](../../databaseexternalsrssettingsbuilder/)
* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


