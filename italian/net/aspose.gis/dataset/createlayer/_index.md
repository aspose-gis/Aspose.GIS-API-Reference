---
title: "Dataset.CreateLayer"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Dataset. Crea un nuovo layer vettoriale e lo apre per l'aggiunta."
type: docs
weight: 70
url: /it/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Crea un nuovo layer vettoriale e lo apre per l'aggiunta.

```csharp
public virtual VectorLayer CreateLayer()
```

### Valore di ritorno

Un [`VectorLayer`](../../vectorlayer/) aperto per la scrittura.

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Crea un nuovo layer vettoriale e lo apre per l'aggiunta.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale del nuovo layer. |

### Valore di ritorno

Un [`VectorLayer`](../../vectorlayer/) aperto per la scrittura.

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Crea un nuovo layer vettoriale e lo apre per l'aggiunta.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| opzioni | DriverOptions | Opzioni di apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale del nuovo layer. |

### Valore di ritorno

Un [`VectorLayer`](../../vectorlayer/) aperto per la scrittura.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La creazione del layer non è supportata per questo dataset. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../gisexception/) | Errore durante la creazione del layer. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Crea un nuovo layer vettoriale con il nome specificato e lo apre per l'aggiunta.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del layer. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale del nuovo layer. |

### Valore di ritorno

Un [`VectorLayer`](../../vectorlayer/) aperto per la scrittura.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La creazione del layer non è supportata per questo dataset. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../gisexception/) | Errore durante la creazione del layer. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Crea un nuovo layer vettoriale con il nome specificato e lo apre per l'aggiunta.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| nome | String | Nome del layer. |
| opzioni | DriverOptions | Opzioni di apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema di riferimento spaziale del nuovo layer. |

### Valore di ritorno

Un [`VectorLayer`](../../vectorlayer/) aperto per la scrittura.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| NotSupportedException | La creazione del layer non è supportata per questo dataset. |
| IOException | Si è verificato un errore di I/O. |
| [GisException](../../gisexception/) | Errore durante la creazione del layer. |

### Vedi anche

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


