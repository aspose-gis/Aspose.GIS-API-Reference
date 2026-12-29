---
title: "Feature.GetValueOrDefault"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод Feature. Получает значение атрибута или DefaultValue, если значение не установлено или равно null."
type: docs
weight: 40
url: /ru/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Получает значение атрибута или [`DefaultValue`](../../featureattribute/defaultvalue/), если значение не установлено или `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Этот метод автоматически преобразует значение к типу, указанному в параметре обобщенного типа.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Получает значение атрибута или [`DefaultValue`](../../featureattribute/defaultvalue/), если значение не установлено или `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributeName | String | Имя атрибута. |
| defaultValue | Object | Значение, которое возвращается, если значение атрибута отсутствует. Значение по умолчанию — `null`. |

### Возвращаемое значение

Значение атрибута.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Имя атрибута равно `null`. |
| ArgumentException | Атрибут с таким именем не существует в этом слое. |
| InvalidOperationException | Атрибут не заблокирован. |
| InvalidOperationException | Значение этого атрибута не задано для этой функции. |

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Получает значение атрибута или [`DefaultValue`](../../featureattribute/defaultvalue/), если значение не установлено или `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Параметр | Описание |
| --- | --- |
| T | Желаемый тип значения. |
| attributeName | Имя атрибута. |
| defaultValue | Значение, которое возвращается, если значение атрибута отсутствует. |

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

Этот метод автоматически преобразует значение к типу, указанному в параметре обобщенного типа.

### См. также

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


