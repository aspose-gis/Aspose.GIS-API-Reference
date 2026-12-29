---
title: "Feature.GetValue"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Restituisce il valore di un attributo"
type: docs
weight: 30
url: /it/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Ottiene il valore di un attributo.

```csharp
public object GetValue(string attributeName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| attributeName | String | Nome dell'attributo. |

### Valore di ritorno

Valore dell'attributo.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidOperationException | Il valore di questo attributo non è impostato per questa feature. |

## Osservazioni

Se lo strato non richiede che le sue feature abbiano valori per tutti gli attributi definiti per lo strato, questo metodo può generare un'InvalidOperationException quando viene richiesto un valore mancante. Quando si lavora con tali strati, considerare l'uso di [`GetValueOrDefault`](../getvalueordefault/).

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Ottiene il valore di un attributo.

```csharp
public T GetValue<T>(string attributeName)
```

| Parametro | Descrizione |
| --- | --- |
| T | Tipo desiderato per il valore. |
| attributeName | Nome dell'attributo. |

### Valore di ritorno

Valore dell'attributo.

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

Questo metodo converte automaticamente il valore nel tipo richiesto dal parametro di tipo generico.  Se lo strato non richiede che le sue feature abbiano valori per tutti gli attributi definiti per lo strato, questo metodo può generare un'InvalidOperationException quando viene richiesto un valore mancante. Quando si lavora con tali strati, considerare l'uso di [`GetValueOrDefault`](../getvalueordefault/).

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


