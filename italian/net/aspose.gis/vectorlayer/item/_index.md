---
title: "VectorLayer.Item"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "VectorLayer property. Restituisce la Feature all'indice specificato"
type: docs
weight: 70
url: /it/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Restituisce il [`Feature`](../../feature/) all'indice specificato.

```csharp
public virtual Feature this[int index] { get; }
```

| Parametro | Descrizione |
| --- | --- |
| indice | L'indice della feature. |

### Property Value

Il [`Feature`](../../feature/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | viene sollevata se il layer è aperto in sola scrittura. |
| ArgumentOutOfRangeException | L'indice è fuori dall'intervallo. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


