---
title: "Класс Rule"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Symbolizers.Rule. Пользовательское правило для RuleBasedSymbolizer."
type: docs
weight: 4370
url: /ru/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Пользовательское правило для [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Определяет, должно ли \"filter-rule\" применять символизатор к объекту. Если возвращает `true`, символизатор используется; в противном случае объект пропускается. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Возвращает значение, указывающее, является ли это правило "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Возвращает значение, указывающее, является ли это правило "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Символизатор, применяемый к объекту. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Создаёт новое правило, которое применяет символизатор к объекту, когда он не соответствует ни одному правилу фильтра. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Создаёт новое правило, которое применяет символизатор к объекту, когда он проходит фильтр. |

### См. также

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


