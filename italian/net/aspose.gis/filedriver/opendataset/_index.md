---
title: "FileDriver.OpenDataset"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Apre il dataset"
type: docs
weight: 80
url: /it/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Apre il dataset.

```csharp
public Dataset OpenDataset(string path)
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
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Apre il dataset.

```csharp
public Dataset OpenDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Apre il dataset.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Apre il dataset.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Errore nella lettura del dataset. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i dataset (vedi [`CanOpenDatasets`](../canopendatasets/)). |

### Vedi anche

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


