---
title: "Feature.GetValues"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Restituisce i valori di tutti gli attributi in un array"
type: docs
weight: 50
url: /it/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Restituisce i valori di tutti gli attributi in un array.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valori | Object[] | L'array in cui copiare i valori degli attributi. |
| defaultValue | Oggetto | Il valore da restituire se il valore dell'attributo è mancante (non impostato). Il valore predefinito è `null`. Considera di usare 'DBNull.Value' per distinguere tra valori 'non impostati' e '`null`'. |

### Valore di ritorno

Un numero di attributi copiati.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento è `null`. |
| InvalidOperationException | L'attributo non è bloccato. |

## Osservazioni

Gli attributi dei valori della feature vengono copiati nell'array dei valori passato come parametro. Per gli attributi con valore non impostato, viene restituito il parametro 'unsetValue' specificato. La lunghezza dell'array dei valori non deve corrispondere al numero di attributi nella feature. Se la lunghezza dell'array è maggiore del numero di attributi, tutti i valori degli attributi vengono copiati nell'array; se è minore, vengono copiati solo il numero di valori pari alla lunghezza dell'array, a partire dal valore dell'attributo con indice 0.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


