---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà FileGdbOptions. Se le coordinate devono essere in un intervallo valido"
type: docs
weight: 30
url: /it/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Indica se le coordinate devono trovarsi nell'intervallo valido.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Osservazioni

Questa è un'opzione di creazione e non influisce sulla lettura e modifica. Se impostato a `true` verrà sollevata un'eccezione al tentativo di scrivere una coordinata con valori fuori dall'intervallo valido. Se impostato a `false` tale coordinata verrà scritta silenziosamente. L'intervallo valido è definito da [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Consultare la documentazione di [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) per leggere come l'intervallo valido è determinato dalla griglia di precisione delle coordinate. Il valore predefinito è `false`.

### Vedi anche

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


