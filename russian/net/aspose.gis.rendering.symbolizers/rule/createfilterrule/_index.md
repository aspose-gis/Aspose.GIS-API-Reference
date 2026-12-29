---
title: "Rule.CreateFilterRule"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Rule метод. Создаёт новое правило, которое применяет символизатор к объекту, когда он проходит фильтр"
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Создаёт новое правило, которое применяет символизатор к объекту, когда он проходит фильтр.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | Func`2 | Определяет, когда следует использовать символизатор. |
| symbolizer | VectorSymbolizer | Символизатор для применения. |

### Возвращаемое значение

Новый объект Rule.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Filter равен `null`. |

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


