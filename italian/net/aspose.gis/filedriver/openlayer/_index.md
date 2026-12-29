---
title: "FileDriver.OpenLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Apre il layer per la lettura."
type: docs
weight: 90
url: /it/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Apre il livello per la lettura.

```csharp
public VectorLayer OpenLayer(string path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer vettoriali (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Apre il livello per la lettura.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer vettoriali (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Apre il livello per la lettura.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer vettoriali (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Apre il livello per la lettura.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura della feature dal file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può aprire i layer vettoriali (vedi [`CanOpenLayers`](../canopenlayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


