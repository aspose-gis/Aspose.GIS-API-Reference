---
title: "AbstractPath.Open"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo AbstractPath. Apre questo AbstractPath come file"
type: docs
weight: 120
url: /it/net/aspose.gis/abstractpath/open/
---
## AbstractPath.Open method

Apre questo `AbstractPath` come file.

```csharp
public abstract Stream Open(FileAccess access)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| accesso | FileAccess | Specifica un sottoinsieme di operazioni che possono essere eseguite su uno Stream. |

### Valore di ritorno

Uno Stream aperto con il FileAccess specificato.

## Osservazioni

Se *access* ha il flag Write impostato e il file non esiste, un erede deve crearlo.  Un `AbstractPath` può essere aperto più volte da `Aspose.GIS`. Questo è necessario per leggere un file in modo indipendente con più stream. Non dovresti memorizzare nella cache il risultato, ma restituire un nuovo Stream ogni volta che questo metodo viene chiamato.

### Vedi anche

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


