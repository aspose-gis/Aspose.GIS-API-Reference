---
title: "FileDriver.CreateLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Crea la capa y la abre para añadir."
type: docs
weight: 60
url: /es/net/aspose.gis/filedriver/createlayer/
---
## CreateLayer(string) {#createlayer_4}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(string path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath) {#createlayer}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(AbstractPath path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions) {#createlayer_5}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions) {#createlayer_1}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, SpatialReferenceSystem) {#createlayer_7}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(string path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Utilice [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) para comprobar si el sistema de referencia espacial es compatible. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, SpatialReferenceSystem) {#createlayer_3}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(AbstractPath path, SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Utilice [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) para comprobar si el sistema de referencia espacial es compatible. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(string, DriverOptions, SpatialReferenceSystem) {#createlayer_6}

Crea la capa y la abre para agregar.

```csharp
public VectorLayer CreateLayer(string path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Utilice [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) para comprobar si el sistema de referencia espacial es compatible. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateLayer(AbstractPath, DriverOptions, SpatialReferenceSystem) {#createlayer_2}

Crea la capa y la abre para agregar.

```csharp
public abstract VectorLayer CreateLayer(AbstractPath path, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../../vectorlayer/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Utilice [`SupportsSpatialReferenceSystem`](../supportsspatialreferencesystem/) para comprobar si el sistema de referencia espacial es compatible. |
| NotSupportedException | El controlador no puede crear capas vectoriales (ver [`CanCreateLayers`](../cancreatelayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


