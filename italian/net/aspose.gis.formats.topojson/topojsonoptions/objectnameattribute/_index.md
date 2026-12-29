---
title: "TopoJsonOptions.ObjectNameAttribute"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà TopoJsonOptions. Nome dell'attributo che riflette il nome dell'oggetto che contiene una feature"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.topojson/topojsonoptions/objectnameattribute/
---
## TopoJsonOptions.ObjectNameAttribute property

Nome dell'attributo che riflette il nome dell'oggetto che contiene una feature.

```csharp
public string ObjectNameAttribute { get; set; }
```

## Osservazioni

TopoJSON può contenere un numero qualsiasi di oggetti nominati. Ogni oggetto di questo tipo può contenere più feature. Consulta la specifica TopoJSON per maggiori dettagli sugli oggetti nominati. Durante la lettura di TopoJSON, questa proprietà specifica quale attributo deve riflettere il nome dell'oggetto che contiene una feature. Durante la scrittura di TopoJSON, questa proprietà specifica quale attributo deve essere usato per raggruppare le feature negli oggetti. Il valore predefinito è "topojson_object_name".

### Vedi anche

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


