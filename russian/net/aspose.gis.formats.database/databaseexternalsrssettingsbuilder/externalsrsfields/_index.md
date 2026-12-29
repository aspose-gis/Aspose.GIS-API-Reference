---
title: "DatabaseExternalSrsSettingsBuilder.ExternalSrsFields"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод DatabaseExternalSrsSettingsBuilder. Указывает специальные имена полей, из которых читается информация о дополнительно запрашиваемых системах пространственных ссылок"
type: docs
weight: 20
url: /ru/net/aspose.gis.formats.database/databaseexternalsrssettingsbuilder/externalsrsfields/
---
## DatabaseExternalSrsSettingsBuilder.ExternalSrsFields method

Указывает специальные имена полей, из которых следует считывать информацию о дополнительно запрошенных системах координат.

```csharp
public DatabaseExternalSrsSettingsBuilder ExternalSrsFields(string authSridField, 
    string srTextField)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| authSridField | String | Поле для чтения идентификатора пространственной ссылки, по умолчанию: auth_srid. |
| srTextField | String | Поле для чтения системы координат, представленной в формате WKT, по умолчанию: srtext. |

### Возвращаемое значение

[`DatabaseExternalSrsSettingsBuilder`](../)

## Примечания

Не требуется задавать, если ваши поля имеют имена по умолчанию auth_srid и srtext.

### См. также

* class [DatabaseExternalSrsSettingsBuilder](../)
* namespace [Aspose.Gis.Formats.Database](../../databaseexternalsrssettingsbuilder/)
* assembly [Aspose.GIS](../../../)


