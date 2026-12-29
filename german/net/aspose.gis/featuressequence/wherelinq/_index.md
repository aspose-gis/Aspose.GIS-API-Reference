---
title: "FeaturesSequence.WhereLinq"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "FeaturesSequence-Methode. Kombiniert Auswahlkriterien zu einer einzigen Abfrage unter Verwendung von linq"
type: docs
weight: 110
url: /de/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Kombiniert Auswahlkriterien zu einer einzigen Abfrage mit linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| filteringPredicate | Func`2 | Lambda-Funktion zum Filtern. |

### Rückgabewert

Features mit Attributwert, der die Auswahlbedingungen erfüllt.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NullReferenceException | Falls die Basissequenz null ist oder das Prädikat null ist. |

### Siehe auch

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)


