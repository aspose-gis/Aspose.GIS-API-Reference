---
title: "Feature.SetValue"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Imposta un nuovo valore di un attributo."
type: docs
weight: 100
url: /it/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Imposta un nuovo valore per un attributo.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parametro | Descrizione |
| --- | --- |
| T | Il tipo del valore. |
| attributeName | Il nome dell'attributo. |
| valore | Il valore dell'attributo. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il nome dell'attributo è `null`. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| InvalidOperationException | L'attributo non è bloccato. |
| InvalidCastException | Il tipo del valore non implementa IConvertible. |
| FormatException | Conversione fallita perché il valore è in formato errato. |
| OverflowException | Conversione fallita a causa di overflow. |

## Osservazioni

Questo metodo converte automaticamente il valore al tipo dell'attributo.

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


