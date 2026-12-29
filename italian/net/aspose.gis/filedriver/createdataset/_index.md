---
title: "FileDriver.CreateDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Crea un dataset."
type: docs
weight: 50
url: /it/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Crea un dataset.

```csharp
public Dataset CreateDataset(string path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del dataset. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella creazione del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Crea un dataset.

```csharp
public Dataset CreateDataset(AbstractPath path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella creazione del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Crea un dataset.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del dataset. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella creazione del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crea un dataset.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del dataset. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`Dataset`](../../dataset/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella creazione del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | Il dataset esiste già. |

### Vedi anche

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


