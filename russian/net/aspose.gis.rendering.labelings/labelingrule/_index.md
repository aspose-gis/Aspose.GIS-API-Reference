---
title: "Класс LabelingRule"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Класс Aspose.Gis.Rendering.Labelings.LabelingRule. Пользовательское правило для RuleBasedLabeling"
type: docs
weight: 4080
url: /ru/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Пользовательское правило для [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Определяет, должно ли "filter-rule" применять маркировку к объекту. Если возвращает `true`, маркировка используется; иначе объект пропускается. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Возвращает значение, указывающее, является ли это правило "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Возвращает значение, указывающее, является ли это правило "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Маркировка, применяемая к объекту. |

## Методы

| Имя | Описание |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Создаёт новое правило, которое применяет маркировку к объекту, когда он не соответствует ни одному правилу фильтра. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Создаёт новое правило, которое применяет маркировку к объекту, когда он проходит фильтр. |

### См. также

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


