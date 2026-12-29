---
title: "Feature.GetValue"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Получает значение атрибута"
type: docs
weight: 30
url: /ru/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Получает значение атрибута.

```csharp
public object GetValue(string attributeName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeName | String | Имя атрибута. |

### Возвращаемое значение

Значение атрибута.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Имя атрибута равно `null`. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| InvalidOperationException | Атрибут не заблокирован. |
| InvalidOperationException | Значение этого атрибута не задано для этой функции. |

## Примечания

Если слой не требует, чтобы его объекты имели значения для всех атрибутов, определённых для слоя, этот метод может вызвать InvalidOperationException при запросе отсутствующего значения. При работе с такими слоями рекомендуется использовать [`GetValueOrDefault`](../getvalueordefault/).

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Получает значение атрибута.

```csharp
public T GetValue<T>(string attributeName)
```

| Параметр | Описание |
| --- | --- |
| T | Желаемый тип значения. |
| attributeName | Имя атрибута. |

### Возвращаемое значение

Значение атрибута.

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

Этот метод автоматически преобразует значение к типу, указанному в параметре обобщённого типа. Если слой не требует, чтобы его объекты имели значения для всех атрибутов, определённых для слоя, этот метод может вызвать InvalidOperationException при запросе отсутствующего значения. При работе с такими слоями рекомендуется использовать [`GetValueOrDefault`](../getvalueordefault/).

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


