---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà TopoJsonOptions. Specifica il numero di quantizzazione da utilizzare per quantizzare le coordinate e codificare in delta gli archi nell'output TopoJSON"
type: docs
weight: 50
url: /it/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Specifica il numero di quantizzazione da utilizzare per quantizzare le coordinate e codificare in delta gli archi nel TopoJSON di output.

```csharp
public int? QuantizationNumber { get; set; }
```

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException | L'argomento è inferiore a due. |

## Osservazioni

Questa è un'opzione di scrittura - non influisce sulla lettura. Questa opzione è mutuamente esclusiva con [`Transform`](../transform/) - solo una delle due opzioni può essere non `null`. Se non è `null`, le coordinate dell'output TopoJSON sono quantizzate e gli archi sono codificati in delta con il numero di quantizzazione specificato. Il numero di quantizzazione determina il numero massimo di valori esprimibili per dimensione nelle coordinate quantizzate risultanti; tipicamente si sceglie una potenza di dieci. Il valore predefinito è `null`.

### Vedi anche

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


