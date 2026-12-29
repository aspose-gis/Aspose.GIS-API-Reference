---
title: "VectorLayer.Create"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo VectorLayer. Crea il layer e lo apre per aggiungere nuove feature"
type: docs
weight: 10
url: /it/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Crea il layer e lo apre per aggiungere nuove feature.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |

### Valore di ritorno

Un layer di sola scrittura

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Crea il layer e lo apre per aggiungere nuove feature.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un layer di sola scrittura

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Crea il layer e lo apre per aggiungere nuove feature.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |

### Valore di ritorno

Un layer di sola scrittura

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Crea il layer e lo apre per aggiungere nuove feature.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un layer di sola scrittura

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella scrittura della feature nel file. |
| IOException | Si è verificato un errore di I/O. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Crea il layer e lo apre per l'aggiunta.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Crea il layer e lo apre per l'aggiunta.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Crea il layer e lo apre per l'aggiunta.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Crea il layer e lo apre per l'aggiunta.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| driver | FileDriver | Driver da utilizzare. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentNullException | Il percorso è `null`. |
| ArgumentException | L'oggetto Options ha un tipo non corretto per questo driver. |
| [GisException](../../gisexception/) | Errore nella lettura o scrittura della feature da/al file. |
| IOException | Si è verificato un errore di I/O. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. Usa [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) per verificare se il sistema di riferimento spaziale è supportato. |

### Vedi anche

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


