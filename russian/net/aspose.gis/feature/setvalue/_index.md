---
title: "Feature.SetValue"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Устанавливает новое значение атрибута."
type: docs
weight: 100
url: /ru/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Устанавливает новое значение атрибута.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Параметр | Описание |
| --- | --- |
| T | Тип значения. |
| attributeName | Имя атрибута. |
| значение | Значение атрибута. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Имя атрибута равно `null`. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| InvalidOperationException | Атрибут не заблокирован. |
| InvalidCastException | Тип значения не реализует IConvertible. |
| FormatException | Преобразование не удалось, потому что значение имеет неверный формат. |
| OverflowException | Преобразование не удалось из‑за переполнения. |

## Примечания

Этот метод автоматически преобразует значение к типу атрибута.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


