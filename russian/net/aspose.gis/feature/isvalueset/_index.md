---
title: "Feature.IsValueSet"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Проверяет, установлено ли значение атрибута в этом объекте."
type: docs
weight: 90
url: /ru/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Проверяет, установлено ли значение атрибута в этом объекте.

```csharp
public bool IsValueSet(string attributeName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeName | String | Имя атрибута. |

### Возвращаемое значение

`true` если значение указанного атрибута установлено; иначе `false`.

### Исключения

| исключение | условие |
| --- | --- |
| InvalidOperationException | Атрибут не заблокирован. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| ArgumentNullException | Имя атрибута равно `null`. |

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


