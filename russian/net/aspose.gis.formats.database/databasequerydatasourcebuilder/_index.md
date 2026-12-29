---
title: "Класс DatabaseQueryDataSourceBuilder"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Formats.Database.DatabaseQueryDataSourceBuilder. Предоставляет возможность настроить запрос к базе данных для извлечения геопространственной информации."
type: docs
weight: 1750
url: /ru/net/aspose.gis.formats.database/databasequerydatasourcebuilder/
---
## DatabaseQueryDataSourceBuilder class

Обеспечивает возможность настройки запроса к базе данных для извлечения геопространственной информации.

```csharp
public class DatabaseQueryDataSourceBuilder
```

## Методы

| Имя | Описание |
| --- | --- |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute)(string, AttributeDataType) | Настраивает имя поля, которое будет содержать информацию для атрибута объекта. |
| [AddAttribute](../../aspose.gis.formats.database/databasequerydatasourcebuilder/addattribute/#addattribute_1)(string, AttributeDataType, DbType) | Настраивает имя поля, которое будет содержать информацию для атрибута объекта. |
| [AsTrackableForChanges](../../aspose.gis.formats.database/databasequerydatasourcebuilder/astrackableforchanges/)(string, string, bool, string) | Настройте результирующий слой для отслеживания изменений и создайте источник данных для синхронизации внесённых изменений. |
| [Build](../../aspose.gis.formats.database/databasequerydatasourcebuilder/build/)() | Метод получает реализацию [`IDatabaseDataSource`](../idatabasedatasource/) |
| [GeometryField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/)(string) | Настраивает имя поля, из которого будет извлечена геометрия. |
| [SridField](../../aspose.gis.formats.database/databasequerydatasourcebuilder/sridfield/)(string) | Настройка имени поля запроса, которое будет содержать идентификатор системы координат (srid). |
| [UseExternalSrsFromQuery](../../aspose.gis.formats.database/databasequerydatasourcebuilder/useexternalsrsfromquery/)(string) | Позволяет настроить источник данных для использования сторонних данных системы координат, обходя предустановленные данные в библиотеке Aspose.GIS. |

### См. также

* namespace [Aspose.Gis.Formats.Database](../../aspose.gis.formats.database/)
* assembly [Aspose.GIS](../../)


