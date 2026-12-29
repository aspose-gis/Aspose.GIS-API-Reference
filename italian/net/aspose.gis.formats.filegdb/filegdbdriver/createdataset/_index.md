---
title: "FileGdbDriver.CreateDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileGdbDriver. Crea un dataset"
type: docs
weight: 50
url: /it/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Crea un dataset.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del dataset. |
| opzioni | FileGdbOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../../aspose.gis/dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire dataset (vedi [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crea un dataset.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../../aspose.gis/dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire dataset (vedi [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Crea un dataset.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |
| opzioni | FileGdbOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../../aspose.gis/dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire dataset (vedi [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


