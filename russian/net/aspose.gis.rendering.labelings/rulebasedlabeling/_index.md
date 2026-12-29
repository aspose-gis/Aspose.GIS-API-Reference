---
title: "Класс RuleBasedLabeling"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Labelings.RuleBasedLabeling. Применяет маркировку к объекту в соответствии с пользовательскими правилами"
type: docs
weight: 4140
url: /ru/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

Применяет маркировку к объекту в соответствии с пользовательскими правилами.

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | Получает количество правил. |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | Получает правило по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | Добавляет правило. |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | Добавляет новый [`LabelingRule`](../labelingrule/). |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | Добавляет маркировку, которая будет применяться к объектам, не соответствующим ни одному правилу фильтрации. |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | Возвращает перечислитель, который перебирает правила. |

### См. также

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


