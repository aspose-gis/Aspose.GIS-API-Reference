---
title: "FileDriver.OpenDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Abre el conjunto de datos"
type: docs
weight: 80
url: /es/net/aspose.gis/filedriver/opendataset/
---
## OpenDataset(string) {#opendataset_2}

Abre el conjunto de datos.

```csharp
public Dataset OpenDataset(string path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al conjunto de datos. |

### Valor devuelto

Una instancia de [`Dataset`](../../dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath) {#opendataset}

Abre el conjunto de datos.

```csharp
public Dataset OpenDataset(AbstractPath path)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |

### Valor devuelto

Una instancia de [`Dataset`](../../dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(string, DriverOptions) {#opendataset_3}

Abre el conjunto de datos.

```csharp
public Dataset OpenDataset(string path, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al conjunto de datos. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../../dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Abre el conjunto de datos.

```csharp
public virtual Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../../dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


