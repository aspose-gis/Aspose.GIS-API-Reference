---
title: "FeatureAttribute.DefaultValue"
second_title: "Aspose.GIS för .NET API-referens"
description: "FeatureAttribute egenskap. Hämtar eller sätter ett värde för attributet som indikerar saknad data"
type: docs
weight: 50
url: /sv/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Hämtar eller anger ett värde för attributet som indikerar saknad data.

```csharp
public object DefaultValue { get; set; }
```

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Attributet är låst. |
| InvalidOperationException | Attributet tillåter inte `null`-värden. |

## Anmärkningar

Detta är värdet som representerar en saknad informationsbit när ett attribut inte tillåter `null`-värdet. För attribut som tillåter `null`-värden ([`CanBeNull`](../canbenull/) == `true`), är `DefaultValue` `null` om det inte uttryckligen ändras.

### Se även

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)


