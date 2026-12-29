---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "FeaturesSequence-methode. Combineert selectiekriteria in één query met behulp van linq"
type: docs
weight: 110
url: /nl/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Combineert selectiecriteria tot één query met behulp van linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filteringPredicate | Func`2 | Lambda-functie voor filteren. |

### Retourwaarde

Features met attribuutwaarde die voldoet aan de selecteervoorwaarden.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NullReferenceException | Als de basisreeks `null` is of het predicaat `null` is. |

### Zie ook

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


