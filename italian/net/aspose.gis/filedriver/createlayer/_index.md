---
title: "FileDriver.CreateLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileDriver. Crea il layer e lo apre per aggiungere."
type: docs
weight: 60
url: /it/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(string path)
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
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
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
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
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
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Crea il layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crea il layer e lo apre per l'aggiunta.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |
| NotSupportedException | Il driver non può creare layer vettoriali (vedi [`CanCreateLayers`](../cancreatelayers/)). |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


