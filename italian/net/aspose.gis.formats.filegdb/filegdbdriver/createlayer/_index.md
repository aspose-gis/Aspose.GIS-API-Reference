---
title: "FileGdbDriver.CreateLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo FileGdbDriver. Crea un layer e lo apre per aggiungere nuove feature"
type: docs
weight: 60
url: /it/net/aspose.gis.formats.filegdb/filegdbdriver/createlayer/
---
## CreateLayer(string, FileGdbOptions) {#createlayer_8}

Crea un layer e lo apre per aggiungere nuove feature.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | FileGdbOptions | Opzioni specifiche del driver. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, FileGdbOptions, SpatialReferenceSystem) {#createlayer_9}

Crea un layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(string path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | String | Percorso del file. |
| opzioni | FileGdbOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crea un layer e lo apre per l'aggiunta.

```csharp
public override VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | DriverOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, FileGdbOptions, SpatialReferenceSystem) {#createlayer_3}

Crea un layer e lo apre per l'aggiunta.

```csharp
public VectorLayer CreateLayer(AbstractPath path, FileGdbOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | AbstractPath | Percorso del file. |
| opzioni | FileGdbOptions | Opzioni specifiche del driver. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale. |

### Valore di ritorno

Un'istanza di [`VectorLayer`](../../../aspose.gis/vectorlayer/).

### Eccezioni

| eccezione | condizione |
| --- | --- |
| InvalidOperationException | Il layer esiste già. |
| NotSupportedException | Il sistema di riferimento spaziale non è supportato dal driver. |

### Vedi anche

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


