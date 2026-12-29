---
title: "RuleBasedSymbolizer.Add"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Метод RuleBasedSymbolizer. Добавляет новое Rule"
type: docs
weight: 40
url: /ru/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

Добавляет новый [`Rule`](../../rule/).

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | Func`2 | Определяет, когда символизатор должен применяться к объекту. |
| symbolizer | VectorSymbolizer | Символизатор, применяемый к объекту, когда *filter* возвращает true. |

### См. также

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

Добавляет правило.

```csharp
public void Add(Rule rule)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| правило | Rule | Правило для добавления. |

### Исключения

| исключение | условие |
| --- | --- |
| ArgumentNullException | Аргумент равен `null`. |

### См. также

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)


