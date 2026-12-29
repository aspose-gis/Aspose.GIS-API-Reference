---
title: "Класс Feature"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Feature. Географический объект, состоящий из геометрии и пользовательских атрибутов"
type: docs
weight: 1620
url: /ru/net/aspose.gis/feature/
---
## Feature class

Географический объект, состоящий из геометрии и пользовательских атрибутов.

```csharp
public class Feature
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Получает или задает геометрию объекта. Не может быть `null`, используйте [`Null`](../../aspose.gis.geometries/geometry/null/) для указания отсутствующей геометрии. |

## Методы

| Имя | Описание |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Копирует значения атрибутов из другого объекта. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Получает значение атрибута. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Получает значение атрибута. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Получает значение атрибута или [`DefaultValue`](../featureattribute/defaultvalue/), если значение не установлено или `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Получает значение атрибута или [`DefaultValue`](../featureattribute/defaultvalue/), если значение не установлено или `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Получает значение атрибута или [`DefaultValue`](../featureattribute/defaultvalue/), если значение не установлено или `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Возвращает значения всех атрибутов в массиве. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Возвращает значения всех атрибутов в массиве. Рассмотрите возможность использования метода [`GetValues`](./getvalues/) для избежания дополнительного выделения памяти. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Получает значения последовательности атрибутов в виде списка. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Определяет, был ли указанный атрибут явно установлен в значение `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Проверяет, установлено ли значение атрибута в этом объекте. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Устанавливает новое значение атрибута. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Устанавливает значение атрибута в `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Устанавливает новые значения для всех атрибутов. Также рассмотрите возможность использования метода [`CopyValues`](./copyvalues/) для упрощения установки значений одним вызовом. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Удаляет значение атрибута из этого объекта. |

### См. также

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)


