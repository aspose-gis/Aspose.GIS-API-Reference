---
title: "Класс RuleBasedSymbolizer"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer class. Применяет символизатор к геометриям объектов в соответствии с пользовательскими правилами"
type: docs
weight: 4380
url: /ru/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

Применяет символизатор к геометриям объектов в соответствии с пользовательскими правилами.

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | Получает количество правил. |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | Получает правило по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | Добавляет правило. |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Добавляет новое [`Rule`](../rule/). |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | Добавляет символизатор, который будет применён к объектам, не соответствующим ни одному правилу фильтрации. |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | Возвращает перечислитель, который перебирает правила. |

### См. также

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


