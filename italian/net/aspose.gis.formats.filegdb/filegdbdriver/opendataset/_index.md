---
title: "FileGdbDriver.OpenDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileGdbDriver. Apre il dataset"
type: docs
weight: 80
url: /it/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Apre il dataset.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del layer dal dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Apre il dataset.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del layer dal dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Apre il dataset.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Errore nella lettura del layer dal dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


