---
title: "FileGdbOptions.GeometryFieldName"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Свойство FileGdbOptions. Имя поля геометрии"
type: docs
weight: 50
url: /ru/net/aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/
---
## FileGdbOptions.GeometryFieldName property

Имя поля геометрии.

```csharp
public string GeometryFieldName { get; set; }
```

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentException | Значение не является допустимым именем поля. Допустимое имя поля должно: Не быть `null` и не быть пустым; начинаться с латинской буквы или подчёркивания; содержать только латинские буквы, цифры или подчёркивания. |

## Примечания

Это параметр создания и он не влияет на чтение и редактирование. Определяет имя поля геометрии (столбца). По умолчанию — "SHAPE". Если любой атрибут в [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) имеет имя, равное значению этого свойства, то этот атрибут будет переименован.

### См. также

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


