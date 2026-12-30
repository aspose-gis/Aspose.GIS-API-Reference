---
title: "Dataset.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Crea una nueva capa vectorial y la abre para añadir datos"
type: docs
weight: 70
url: /es/net/aspose.gis/dataset/createlayer/
---
## CreateLayer() {#createlayer}

Crea una nueva capa vectorial y la abre para añadir.

```csharp
public virtual VectorLayer CreateLayer()
```

### Valor devuelto

Una [`VectorLayer`](../../vectorlayer/) abierta para escritura.

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(SpatialReferenceSystem) {#createlayer_2}

Crea una nueva capa vectorial y la abre para añadir.

```csharp
public virtual VectorLayer CreateLayer(SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial de la nueva capa. |

### Valor devuelto

Una [`VectorLayer`](../../vectorlayer/) abierta para escritura.

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(DriverOptions, SpatialReferenceSystem) {#createlayer_1}

Crea una nueva capa vectorial y la abre para añadir.

```csharp
public virtual VectorLayer CreateLayer(DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| opciones | DriverOptions | Opciones de apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial de la nueva capa. |

### Valor devuelto

Una [`VectorLayer`](../../vectorlayer/) abierta para escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La creación de capas no está soportada para este conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../gisexception/) | Error al crear la capa. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_4}

Crea una nueva capa vectorial con el nombre especificado y la abre para añadir.

```csharp
public virtual VectorLayer CreateLayer(string name, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre de la capa. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial de la nueva capa. |

### Valor devuelto

Una [`VectorLayer`](../../vectorlayer/) abierta para escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La creación de capas no está soportada para este conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../gisexception/) | Error al crear la capa. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_3}

Crea una nueva capa vectorial con el nombre especificado y la abre para añadir.

```csharp
public virtual VectorLayer CreateLayer(string name, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre de la capa. |
| opciones | DriverOptions | Opciones de apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial de la nueva capa. |

### Valor devuelto

Una [`VectorLayer`](../../vectorlayer/) abierta para escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La creación de capas no está soportada para este conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| [GisException](../../gisexception/) | Error al crear la capa. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


