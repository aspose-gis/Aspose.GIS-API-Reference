---
title: "Feature.GetValuesDump"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Restituisce i valori di tutti gli attributi in un array. Considera di usare il metodo GetValues per evitare ulteriori allocazioni di memoria."
type: docs
weight: 60
url: /it/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Restituisce i valori di tutti gli attributi in un array. Considera di usare il metodo [`GetValues`](../getvalues/) per evitare ulteriori allocazioni di memoria.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| defaultValue | Oggetto | Il valore da restituire se il valore dell'attributo è mancante (non impostato). Il valore predefinito è `null`. Considera di usare 'DBNull.Value' per distinguere tra valori 'non impostati' e '`null`'. |

### Valore di ritorno

Un nuovo array in cui copiare i valori degli attributi.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| InvalidOperationException | L'attributo non è bloccato. |

## Osservazioni

Gli attributi di valore della feature vengono copiati nell'array dei valori passato come parametro. Per gli attributi con valore non impostato, viene restituito il parametro 'unsetValue' specificato.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


