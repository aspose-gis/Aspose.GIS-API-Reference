---
title: "TopoJsonOptions.Transform"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà TopoJsonOptions. Specifica l'oggetto di trasformazione da utilizzare per quantizzare le coordinate e codificare in delta gli archi nell'output TopoJSON"
type: docs
weight: 60
url: /it/net/aspose.gis.formats.topojson/topojsonoptions/transform/
---
## TopoJsonOptions.Transform property

Specifica l'oggetto di trasformazione da utilizzare per quantizzare le coordinate e codificare in delta gli archi nel TopoJSON di output.

```csharp
public TopoJsonTransform Transform { get; set; }
```

## Osservazioni

Questa è un'opzione di scrittura - non influisce sulla lettura. Questa opzione è mutuamente esclusiva con [`QuantizationNumber`](../quantizationnumber/) - solo una delle due opzioni può essere non `null`. Se non è `null`, le coordinate dell'output TopoJSON sono quantizzate e gli archi sono codificati in delta con l'oggetto di trasformazione specificato. Consulta la specifica TopoJSON per maggiori dettagli sull'oggetto di trasformazione. Il valore predefinito è `null`.

### Vedi anche

* class [TopoJsonTransform](../../topojsontransform/)
* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


