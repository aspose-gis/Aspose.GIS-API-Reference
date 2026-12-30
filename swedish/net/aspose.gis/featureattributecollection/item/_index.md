---
title: "FeatureAttributeCollection.Item"
second_title: "Aspose.GIS för .NET API-referens"
description: "FeatureAttributeCollection egenskap. Hämtar eller anger FeatureAttribute på det angivna indexet"
type: docs
weight: 30
url: /sv/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Hämtar eller anger [`FeatureAttribute`](../../featureattribute/) på det angivna indexet.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parameter | Beskrivning |
| --- | --- |
| index | Det nollbaserade indexet för attributet att hämta eller ange. |

### Returvärde

Attributet på det angivna indexet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Indexet är utanför intervallet. |
| InvalidOperationException | Försök att ändra en låst samling. |

### Se även

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Hämtar eller anger [`FeatureAttribute`](../../featureattribute/) med ett angivet namn.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parameter | Beskrivning |
| --- | --- |
| namn | Namnet på attributen. |

### Returvärde

Attributet med det angivna namnet, eller `null` om det inte hittas.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Attributnamnet är `null`. |

### Se även

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)


