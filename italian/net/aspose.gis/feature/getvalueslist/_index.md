---
title: "Feature.GetValuesList"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Ottiene i valori di una sequenza di attributi come elenco."
type: docs
weight: 70
url: /it/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Ottiene i valori di una sequenza di attributi come elenco.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parametro | Descrizione |
| --- | --- |
| T | Tipo desiderato per i valori. |
| attributeName | Nome dell'attributo. |
| separator | Una stringa utilizzata per separare il nome dell'attributo e il valore dell'indice della sequenza. |
| count | Numero di valori da restituire (i valori mancanti vengono riempiti con null). |

### Valore di ritorno

Elenco dei valori degli attributi i cui nomi differiscono per valore dell'indice di sequenza.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di questo attributo non è impostato per questa feature. |
| InvalidCastException | Il tipo richiesto non implementa IConvertible. |
| InvalidCastException | Il valore dell'attributo è `null`, ma il tipo richiesto è un tipo valore. |
| FormatException | Conversione fallita perché il valore è in formato errato. |
| OverflowException | Conversione fallita a causa di overflow. |

## Osservazioni

Questo utilizza [`GetValue`](../getvalue/) per ottenere un singolo valore. Pertanto, questo metodo converte automaticamente il valore nel tipo richiesto dal parametro di tipo generico. Se l'attributo con indice 0 non viene trovato, genererà ArgumentException.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


