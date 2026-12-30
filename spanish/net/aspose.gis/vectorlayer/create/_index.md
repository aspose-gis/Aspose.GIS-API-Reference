---
title: "VectorLayer.Create"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Crea la capa y la abre para agregar nuevas features"
type: docs
weight: 10
url: /es/net/aspose.gis/vectorlayer/create/
---
## Create(string, FileDriver) {#create_4}

Crea la capa y la abre para agregar nuevas características.

```csharp
public static VectorLayer Create(string path, FileDriver driver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |

### Valor devuelto

Una capa de solo escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_5}

Crea la capa y la abre para agregar nuevas características.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una capa de solo escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Crea la capa y la abre para agregar nuevas características.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |

### Valor devuelto

Una capa de solo escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Crea la capa y la abre para agregar nuevas características.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una capa de solo escritura.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al escribir la entidad en el archivo. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, SpatialReferenceSystem) {#create_7}

Crea la capa y la abre para agregar.

```csharp
public static VectorLayer Create(string path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Use [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) para verificar si el sistema de referencia espacial es compatible. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, SpatialReferenceSystem) {#create_3}

Crea la capa y la abre para agregar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Use [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) para verificar si el sistema de referencia espacial es compatible. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_6}

Crea la capa y la abre para agregar.

```csharp
public static VectorLayer Create(string path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Use [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) para verificar si el sistema de referencia espacial es compatible. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions, SpatialReferenceSystem) {#create_2}

Crea la capa y la abre para agregar.

```csharp
public static VectorLayer Create(AbstractPath path, FileDriver driver, DriverOptions options, 
    SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al archivo. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Una instancia de [`VectorLayer`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial no es compatible con el controlador. Use [`SupportsSpatialReferenceSystem`](../../filedriver/supportsspatialreferencesystem/) para verificar si el sistema de referencia espacial es compatible. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


