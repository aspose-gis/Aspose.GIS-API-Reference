---
title: "Dataset.OpenLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Dataset. Apre il layer con il nome specificato per la lettura"
type: docs
weight: 130
url: /it/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Apre il layer con il nome specificato per la lettura.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del layer da aprire. |
| opzioni | DriverOptions | Opzioni di apertura. |

### Valore di ritorno

Il layer aperto per la lettura.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Il layer con il nome specificato non esiste; l'oggetto Options ha un tipo errato per questo dataset. |
| ArgumentException | L'oggetto Options ha un tipo errato per questo dataset. |
| ArgumentNullException | Il nome è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal layer. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


