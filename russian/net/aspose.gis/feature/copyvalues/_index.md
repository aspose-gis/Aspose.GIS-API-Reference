---
title: "Feature.CopyValues"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Копирует значения атрибутов из другого объекта"
type: docs
weight: 20
url: /ru/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Копирует значения атрибутов из другого объекта.

```csharp
public void CopyValues(Feature inputFeature)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| inputFeature | Feature | Объект, из которого копируются значения. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| InvalidOperationException | Атрибут не заблокирован. |
| InvalidOperationException | Входное значение равно null, а атрибут в этом объекте не может быть null. |
| [GisException](../../gisexception/) | У атрибута одинаковое имя, но разные типы данных в объектах. |

## Примечания

Этот метод копирует только атрибуты с совпадающими именами.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


