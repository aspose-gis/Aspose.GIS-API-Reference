---
title: "FileGdbOptions.XYTolerance"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà FileGdbOptions. Tolleranza di aggancio X e Y"
type: docs
weight: 100
url: /it/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Tolleranza di snap X e Y.

```csharp
public double? XYTolerance { get; set; }
```

## Osservazioni

Questa è un'opzione di creazione e non influisce sulla lettura e sulla modifica. Questo parametro controlla una tolleranza di aggancio usata per funzionalità avanzate di ArcGIS. Non influisce sul comportamento di Aspose.GIS, ma può essere usata da ArcGIS. L'unità del parametro è l'unità del sistema di riferimento spaziale. Se impostato a `null`, viene usato il valore predefinito. Il valore predefinito dipende dal sistema di riferimento spaziale ed è pari a 0.000000008983153 gradi per i sistemi geografici o 0.001 metri per i sistemi proiettati (i valori sono trasformati nelle unità del sistema di riferimento spaziale). Se il sistema di riferimento spaziale è sconosciuto, il valore predefinito è 0.001.

### Vedi anche

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


