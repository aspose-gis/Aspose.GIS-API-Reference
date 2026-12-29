---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "Rule methode. Maakt een nieuwe regel die een symbolizer toepast op een feature wanneer deze door het filter komt"
type: docs
weight: 20
url: /nl/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Maakt een nieuwe regel die een symbolizer toepast op het object wanneer het door het filter komt.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filter | Func`2 | Bepaalt wanneer de symbolizer gebruikt moet worden. |
| symbolizer | VectorSymbolizer | Symbolizer om toe te passen. |

### Retourwaarde

Het nieuwe Rule-object.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Filter is `null`. |

### Zie ook

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


