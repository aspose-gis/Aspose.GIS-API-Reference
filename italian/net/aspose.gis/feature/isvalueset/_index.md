---
title: "Feature.IsValueSet"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Verifica se il valore dell'attributo è impostato in questa feature"
type: docs
weight: 90
url: /it/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Verifica se il valore dell'attributo è impostato in questa caratteristica.

```csharp
public bool IsValueSet(string attributeName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| attributeName | String | Nome dell'attributo. |

### Valore di ritorno

`true` se il valore per l'attributo specificato è impostato; altrimenti, `false`.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | L'attributo non è bloccato. |
| ArgumentException | L'attributo con questo nome non esiste in questo livello. |
| ArgumentNullException | Il nome dell'attributo è `null`. |

### Vedi anche

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)


