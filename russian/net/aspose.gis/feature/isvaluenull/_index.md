---
title: "Feature.IsValueNull"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Определяет, было ли указанное значение атрибута явно установлено в null."
type: docs
weight: 80
url: /ru/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Определяет, был ли указанный атрибут явно установлен в значение `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeName | String | Имя атрибута. |

### Возвращаемое значение

`true` если значение атрибута `null`; иначе `false`.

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


