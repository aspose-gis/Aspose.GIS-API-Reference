---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FeaturesSequence. Combina i criteri di selezione in un'unica query usando linq"
type: docs
weight: 110
url: /it/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Combina i criteri di selezione in un'unica query usando linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filteringPredicate | Func`2 | Funzione lambda per il filtraggio. |

### Valore di ritorno

Feature con valore di attributo che soddisfa le condizioni di selezione.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NullReferenceException | Se la sequenza base è null o il predicato è null. |

### Vedi anche

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


