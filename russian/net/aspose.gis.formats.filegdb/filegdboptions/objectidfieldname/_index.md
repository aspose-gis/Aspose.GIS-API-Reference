---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FileGdbOptions. Имя поля идентификатора объекта"
type: docs
weight: 90
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Имя поля идентификатора объекта.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Значение не является допустимым именем поля. Допустимое имя поля должно: Не быть `null` и не быть пустым; начинаться с латинской буквы или подчёркивания; содержать только латинские буквы, цифры или подчёркивания. |

## Примечания

Это параметр создания и он не влияет на чтение и редактирование. Определяет имя поля идентификатора объекта (столбца). По умолчанию — "OBJECTID". Если любой атрибут в [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) имеет имя, равное значению этого свойства, то этот атрибут будет переименован.

### См. также

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


