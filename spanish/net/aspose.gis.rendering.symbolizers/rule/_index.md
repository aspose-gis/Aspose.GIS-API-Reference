---
title: "Clase Rule"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Clase Aspose.Gis.Rendering.Symbolizers.Rule. Una regla definida por el usuario para RuleBasedSymbolizer"
type: docs
weight: 4370
url: /es/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

Una regla definida por el usuario para [`RuleBasedSymbolizer`](../rulebasedsymbolizer/).

```csharp
public class Rule
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | Determina si "filter-rule" debe aplicar el simbolizador a la entidad. Si devuelve `true` se usa el simbolizador; de lo contrario, la entidad se omite. |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | Obtiene un valor que indica si esta regla es "else-rule". |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | Obtiene un valor que indica si esta regla es "filter-rule". |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | Simbolizador a aplicar a la entidad. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | Crea una nueva regla que aplica un simbolizador a la entidad siempre que no coincida con ninguna regla de filtro. |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | Crea una nueva regla que aplica un simbolizador a la entidad siempre que pase el filtro. |

### Ver también

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


