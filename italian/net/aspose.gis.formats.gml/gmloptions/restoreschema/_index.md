---
title: "GmlOptions.RestoreSchema"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà GmlOptions. Determina se Aspose.GIS è autorizzato a analizzare gli attributi in un file Gml in cui manca uno schema XML o non può essere caricato. Se impostato su true, il lettore Aspose.GIS non richiede la presenza di uno schema XML. Il valore predefinito è false"
type: docs
weight: 40
url: /it/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Determina se Aspose.GIS può analizzare gli attributi in un file Gml in cui lo schema XML è mancante o non può essere caricato. Se impostato su `true`, il lettore Aspose.GIS non richiede la presenza di uno schema XML. Il valore predefinito è `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Osservazioni

Il driver tenta di analizzare automaticamente le classi di feature e le relative proprietà esaminando il file e cercando oggetti “noti” per determinare l'organizzazione. Sebbene questo approccio sia soggetto a errori, ha il vantaggio di funzionare con i file GML anche se lo schema XML associato è stato perso o non può essere caricato da Internet.

### Vedi anche

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


