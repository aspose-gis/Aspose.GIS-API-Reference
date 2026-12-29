---
title: "LabelingRule.CreateFilterRule"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo LabelingRule. Crea una nuova regola che applica un'etichettatura a una feature ogni volta che supera il filtro."
type: docs
weight: 20
url: /it/net/aspose.gis.rendering.labelings/labelingrule/createfilterrule/
---
## LabelingRule.CreateFilterRule method

Crea una nuova regola che applica un'etichettatura alla feature ogni volta che supera il filtro.

```csharp
public static LabelingRule CreateFilterRule(Func<Feature, bool> filter, Labeling labeling)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filtro | Func`2 | Determina quando l'etichettatura dovrebbe essere usata. |
| etichettatura | Etichettatura | Etichettatura da applicare. |

### Valore di ritorno

Nuovo oggetto LabelingRule.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il filtro è `null`. |

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [LabelingRule](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../labelingrule/)
* assembly [Aspose.GIS](../../../)


