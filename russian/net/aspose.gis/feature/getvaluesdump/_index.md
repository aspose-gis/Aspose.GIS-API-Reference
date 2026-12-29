---
title: "Feature.GetValuesDump"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Возвращает значения всех атрибутов в массиве. Рассмотрите возможность использования метода GetValues, чтобы избежать дополнительного выделения памяти."
type: docs
weight: 60
url: /ru/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Возвращает значения всех атрибутов в массиве. Рассмотрите возможность использования метода [`GetValues`](../getvalues/), чтобы избежать дополнительного выделения памяти.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| defaultValue | Object | Значение, которое возвращается, если значение атрибута отсутствует (не задано). Значение по умолчанию — `null`. Рассмотрите возможность использования 'DBNull.Value' для различения 'не задано' и значений '`null`'. |

### Возвращаемое значение

Новый массив, в который копируются значения атрибутов.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |
| InvalidOperationException | Атрибут не заблокирован. |

## Примечания

Значения атрибутов объекта Feature копируются в массив values, переданный в качестве параметра. Для атрибутов без установленного значения возвращается указанный параметр 'unsetValue'.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


