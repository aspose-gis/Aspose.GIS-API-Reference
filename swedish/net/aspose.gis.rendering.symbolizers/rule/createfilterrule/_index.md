---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS för .NET API-referens"
description: "Rule metod. Skapar en ny regel som tillämpar en symbolizer på feature när den passerar filter"
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Skapar en ny regel som tillämpar en symbolizer på objektet när den passerar filtret.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filter | Func`2 | Bestämmer när symbolizer ska användas. |
| symbolizer | VectorSymbolizer | Symbolizer att tillämpa. |

### Returvärde

Det nya Rule-objektet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Filter är `null`. |

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


