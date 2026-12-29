---
title: "AbstractPath.GetFileName"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo AbstractPath. Restituisce il nome file e l'estensione di questo AbstractPath"
type: docs
weight: 80
url: /it/net/aspose.gis/abstractpath/getfilename/
---
## AbstractPath.GetFileName method

Restituisce il nome file e l'estensione di questo [`AbstractPath`](../).

```csharp
public string GetFileName()
```

### Valore di ritorno

I caratteri dopo l'ultimo carattere [`Separator`](../separator/) nella [`Location`](../location/). Se l'ultimo carattere è il carattere [`Separator`](../separator/), viene restituita una stringa vuota. Se non ci sono caratteri [`Separator`](../separator/) nella [`Location`](../location/), viene restituita la stessa [`Location`](../location/).

## Esempi

Per un `AbstractPath` con [`Location`](../location/) uguale a `"/directory/file.txt"` e [`Separator`](../separator/) uguale a '/'', questo metodo restituisce `"file.txt"`.

### Vedi anche

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


