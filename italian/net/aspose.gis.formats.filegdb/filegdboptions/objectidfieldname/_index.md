---
title: "FileGdbOptions.ObjectIdFieldName"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Proprietà FileGdbOptions. Nome del campo ID oggetto"
type: docs
weight: 90
url: /it/net/aspose.gis.formats.filegdb/filegdboptions/objectidfieldname/
---
## FileGdbOptions.ObjectIdFieldName property

Nome del campo ID oggetto.

```csharp
public string ObjectIdFieldName { get; set; }
```

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Il valore non è un nome di campo valido. Un nome di campo valido deve: Non essere `null` e non essere vuotoIniziare con una lettera latina o un underscoreContenere solo lettere latine, cifre o underscore |

## Osservazioni

Questa è un'opzione di creazione e non influisce sulla lettura e modifica. Definisce il nome del campo ID oggetto (colonna). Il valore predefinito è "OBJECTID". Se qualche attributo in [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) ha un nome uguale al valore di questa proprietà, allora quell'attributo viene rinominato.

### Vedi anche

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)


