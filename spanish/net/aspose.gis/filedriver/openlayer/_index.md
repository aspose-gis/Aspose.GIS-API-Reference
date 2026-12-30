---
title: "FileDriver.OpenLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Abre la capa para lectura."
type: docs
weight: 90
url: /es/net/aspose.gis/filedriver/openlayer/
---
## OpenLayer(string) {#openlayer_2}

Abre la capa para lectura.

```csharp
public VectorLayer OpenLayer(string path)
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
| [GisException](../../gisexception/) | Error al leer la entidad del archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas vectoriales (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Abre la capa para lectura.

```csharp
public VectorLayer OpenLayer(AbstractPath path)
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
| [GisException](../../gisexception/) | Error al leer la entidad del archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas vectoriales (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, DriverOptions) {#openlayer_3}

Abre la capa para lectura.

```csharp
public VectorLayer OpenLayer(string path, DriverOptions options)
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
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer la entidad del archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas vectoriales (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, DriverOptions) {#openlayer_1}

Abre la capa para lectura.

```csharp
public abstract VectorLayer OpenLayer(AbstractPath path, DriverOptions options)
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
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer la entidad del archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir capas vectoriales (ver [`CanOpenLayers`](../canopenlayers/)). |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


