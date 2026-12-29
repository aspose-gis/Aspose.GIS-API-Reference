---
title: "Feature.IsValueNull"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Feature. Determina se l'attributo specificato è stato impostato esplicitamente a valore null"
type: docs
weight: 80
url: /it/net/aspose.gis/feature/isvaluenull/
---
## Feature.IsValueNull method

Determina se l'attributo specificato è stato esplicitamente impostato a valore `null`.

```csharp
public bool IsValueNull(string attributeName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| attributeName | String | Nome dell'attributo. |

### Valore di ritorno

`true` se il valore dell'attributo è `null`; altrimenti, `false`.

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


