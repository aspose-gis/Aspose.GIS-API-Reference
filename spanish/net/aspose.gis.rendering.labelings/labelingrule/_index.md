---
title: "Clase LabelingRule"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Rendering.Labelings.LabelingRule. Una regla definida por el usuario para RuleBasedLabeling"
type: docs
weight: 4080
url: /es/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

Una regla definida por el usuario para [`RuleBasedLabeling`](../rulebasedlabeling/).

```csharp
public class LabelingRule
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | Determina si "filter-rule" debe aplicar etiquetado a la entidad. Si devuelve `true` se usa el etiquetado; de lo contrario, la entidad se omite. |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | Obtiene un valor que indica si esta regla es "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | Obtiene un valor que indica si esta regla es "filter-rule". |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | Etiquetado a aplicar a la entidad. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | Crea una nueva regla que aplica un etiquetado a la entidad siempre que no coincida con ninguna regla de filtro. |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | Crea una nueva regla que aplica un etiquetado a la entidad siempre que pase el filtro. |

### Ver también

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)


