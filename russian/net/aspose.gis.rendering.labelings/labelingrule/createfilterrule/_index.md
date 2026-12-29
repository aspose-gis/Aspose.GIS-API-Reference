---
title: "LabelingRule.CreateFilterRule"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод LabelingRule. Создает новое правило, которое применяет маркировку к объекту, когда он проходит фильтр."
type: docs
weight: 20
url: /ru/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Создаёт новое правило, которое применяет маркировку к объекту, когда он проходит фильтр.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | Func`2 | Определяет, когда следует использовать маркировку. |
| labeling | Labeling | Маркировка для применения. |

### Возвращаемое значение

Новый объект LabelingRule.

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Filter равен `null`. |

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


