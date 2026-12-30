---
title: "LabelingRule.CreateFilterRule"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método LabelingRule. Crea una nueva regla que aplica un labeling a la característica siempre que pase el filtro"
type: docs
weight: 20
url: /es/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Crea una nueva regla que aplica un etiquetado a la entidad siempre que pase el filtro.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filter | Func`2 | Determina cuándo se debe usar labeling. |
| labeling | Labeling | Labeling a aplicar. |

### Valor devuelto

Nuevo objeto LabelingRule.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Filter es `null`. |

### Ver también

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


