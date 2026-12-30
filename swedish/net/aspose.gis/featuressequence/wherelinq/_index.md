---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS för .NET API-referens"
description: "FeaturesSequence-metod. Kombinerar urvalskriterier till en enda fråga med linq"
type: docs
weight: 110
url: /sv/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Kombinerar urvalskriterier till en enda fråga med linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filteringPredicate | Func`2 | Lambda-funktion för filtrering. |

### Returvärde

Funktioner med attributvärde som uppfyller urvalsvillkoren.

### Undantag

| undantag | villkor |
| --- | --- |
| NullReferenceException | Om bassekvensen är null eller predikatet är null. |

### Se även

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


