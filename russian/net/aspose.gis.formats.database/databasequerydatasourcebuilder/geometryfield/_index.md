---
title: "DatabaseQueryDataSourceBuilder.GeometryField"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод DatabaseQueryDataSourceBuilder. Настраивает имя поля, из которого будет извлекаться геометрия"
type: docs
weight: 40
url: /ru/net/aspose.gis.formats.database/databasequerydatasourcebuilder/geometryfield/
---
## DatabaseQueryDataSourceBuilder.GeometryField method

Настраивает имя поля, из которого будет извлечена геометрия.

```csharp
public DatabaseQueryDataSourceBuilder GeometryField(string name)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| имя | String | Имя поля геометрии. |

### Возвращаемое значение

[`DatabaseQueryDataSourceBuilder`](../)

## Примечания

В настоящее время поддерживаемый бинарный формат, т.е. на стороне базы данных методы ST_AsBinary, ST_AsWKB, ST_AsEWKB. И если вы используете методы, отличные от Extended WKB, которые уже содержат srs id (srid), следует использовать дополнительное поле с информацией о srid и настроить его через [`SridField`](../sridfield/).

### См. также

* class [DatabaseQueryDataSourceBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databasequerydatasourcebuilder/)
* assembly [Aspose.GIS](../../../)


