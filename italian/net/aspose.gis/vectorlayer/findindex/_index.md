---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Ricerca dell'indice di una Feature secondo la condizione"
type: docs
weight: 140
url: /it/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Ricerca di un indice di [`Feature`](../../feature/) secondo la condizione.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| corrispondenza | Func`2 | Predicato per la ricerca. |

### Valore di ritorno

L'indice basato su zero della prima occorrenza di un [`Feature`](../../feature/) che corrisponde alle condizioni definite da *match*, se trovata; altrimenti, -1.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Se il predicato è null. |

### Vedi anche

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


