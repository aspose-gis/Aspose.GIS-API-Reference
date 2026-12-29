---
title: "Feature.SetValues"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Imposta nuovi valori per tutti gli attributi. Considera anche di usare il metodo CopyValues per semplificare l'impostazione dei valori in una sola chiamata"
type: docs
weight: 120
url: /it/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Imposta nuovi valori per tutti gli attributi. Considera anche di usare il metodo [`CopyValues`](../copyvalues/) per semplificare l'impostazione dei valori in una sola chiamata.

```csharp
public int SetValues(object[] values)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valori | Object[] | L'array di nuovi valori. |

### Valore di ritorno

Il numero di valori di attributo impostati.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | L'argomento non può essere `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidCastException | Il tipo del valore non implementa IConvertible. |
| FormatException | Conversione fallita perché il valore è in formato errato. |
| OverflowException | Conversione fallita a causa di overflow. |

## Osservazioni

Questo metodo converte automaticamente ciascun valore al tipo dell'attributo. La lunghezza dell'array dei valori non deve corrispondere al numero di attributi nella feature. Se la lunghezza dell'array è maggiore del numero di attributi, tutti i valori dell'array vengono copiati negli attributi; se è minore, solo il numero di valori pari alla lunghezza dell'array viene copiato negli attributi, a partire dal valore dell'attributo con ordine 0.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


