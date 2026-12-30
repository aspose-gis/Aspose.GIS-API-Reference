---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS för .NET API-referens"
description: "LabelingRule metod. Skapar en ny regel som tillämpar märkning på en funktion när den passerar filtret"
type: docs
weight: 20
url: /sv/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Skapar en ny regel som tillämpar en märkning på objektet när den passerar filtret.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filter | Func`2 | Bestämmer när märkning ska användas. |
| märkning | Märkning | Märkning att tillämpa. |

### Returvärde

Nytt LabelingRule‑objekt.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Filter är `null`. |

### Se även

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


