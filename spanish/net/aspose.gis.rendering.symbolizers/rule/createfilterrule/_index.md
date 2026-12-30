---
title: "Rule.CreateFilterRule"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Rule método. Crea una nueva regla que aplica un simbolizador a la entidad siempre que pasa el filtro"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Crea una nueva regla que aplica un simbolizador a la entidad siempre que pase el filtro.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filter | Func`2 | Determina cuándo se debe usar el simbolizador. |
| symbolizer | VectorSymbolizer | Simbolizador a aplicar. |

### Valor devuelto

El nuevo objeto Rule.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Filter es `null`. |

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


