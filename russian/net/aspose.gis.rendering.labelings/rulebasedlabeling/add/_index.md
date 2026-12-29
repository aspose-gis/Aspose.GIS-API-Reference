---
title: "RuleBasedLabeling.Add"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RuleBasedLabeling. Добавляет новый LabelingRule"
type: docs
weight: 40
url: /ru/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Добавляет новый [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | Func`2 | Определяет, когда маркировка должна применяться к объекту. |
| labeling | Labeling | Маркировка, применяемая к объекту, когда *filter* возвращает true. |

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Добавляет правило.

```csharp
public void Add(LabelingRule rule)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| правило | LabelingRule | Правило для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)


