---
title: "Feature.GetValuesList"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Получает значения последовательности атрибутов в виде списка."
type: docs
weight: 70
url: /ru/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Получает значения последовательности атрибутов в виде списка.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Параметр | Описание |
| --- | --- |
| T | Желаемый тип для значений. |
| attributeName | Имя атрибута. |
| separator | Строка, используемая для разделения имени атрибута и индексного значения последовательности. |
| count | Количество возвращаемых значений (отсутствующие значения заполняются null). |

### Возвращаемое значение

Список значений атрибутов, имена которых различаются по индексному значению последовательности.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Имя атрибута равно `null`. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| InvalidOperationException | Атрибут не заблокирован. |
| InvalidOperationException | Значение этого атрибута не задано для этой функции. |
| InvalidCastException | Запрошенный тип не реализует IConvertible. |
| InvalidCastException | Значение атрибута равно `null`, но запрошенный тип является типом-значением. |
| FormatException | Преобразование не удалось, потому что значение имеет неверный формат. |
| OverflowException | Преобразование не удалось из‑за переполнения. |

## Примечания

Это использует [`GetValue`](../getvalue/) для получения единственного значения. Таким образом, этот метод автоматически преобразует значение к типу, указанному в параметре обобщённого типа. Если атрибут с индексом 0 не будет найден, будет сгенерировано исключение ArgumentException.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


