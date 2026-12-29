---
title: "FileGdbOptions.ZTolerance"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà FileGdbOptions. Tolleranza di snap Z"
type: docs
weight: 110
url: /it/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Tolleranza di snap Z.

```csharp
public double? ZTolerance { get; set; }
```

## Osservazioni

Questa è un'opzione di creazione e non influisce sulla lettura e modifica. Questo parametro controlla una tolleranza di snap utilizzata per funzionalità avanzate di ArcGIS. Non influisce sul comportamento di Aspose.GIS, ma può essere usato da ArcGIS. L'unità del parametro è l'unità del sistema di riferimento spaziale. Se impostato a `null`, viene utilizzato il valore predefinito. Se il sistema di riferimento spaziale è sconosciuto o ha meno di tre dimensioni, il valore predefinito è 0.001. Se il sistema di riferimento spaziale ha tre dimensioni, il valore predefinito è 0.001 metri convertiti nell'unità della terza dimensione.

### Vedi anche

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


