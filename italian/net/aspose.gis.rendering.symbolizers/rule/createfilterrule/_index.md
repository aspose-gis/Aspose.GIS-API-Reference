---
title: "Rule.CreateFilterRule"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Rule metodo. Crea una nuova regola che applica un symbolizzatore alla feature ogni volta che supera il filtro"
type: docs
weight: 20
url: /it/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

Crea una nuova regola che applica un simbolizzatore alla feature ogni volta che supera il filtro.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filtro | Func`2 | Determina quando il symbolizzatore dovrebbe essere usato. |
| symbolizer | VectorSymbolizer | Symbolizzatore da applicare. |

### Valore di ritorno

Il nuovo oggetto Rule.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il filtro è `null`. |

### Vedi anche

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)


