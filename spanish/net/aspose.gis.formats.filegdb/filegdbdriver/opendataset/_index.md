---
title: "FileGdbDriver.OpenDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileGdbDriver. Abre el conjunto de datos"
type: docs
weight: 80
url: /es/net/aspose.gis.formats.filegdb/filegdbdriver/opendataset/
---
## OpenDataset(string, FileGdbOptions) {#opendataset_5}

Abre el conjunto de datos.

```csharp
public Dataset OpenDataset(string path, FileGdbOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al conjunto de datos. |
| opciones | FileGdbOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../../../aspose.gis/dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Error al leer la capa del conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, DriverOptions) {#opendataset_1}

Abre el conjunto de datos.

```csharp
public override Dataset OpenDataset(AbstractPath path, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../../../aspose.gis/dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Error al leer la capa del conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenDataset(AbstractPath, FileGdbOptions) {#opendataset_2}

Abre el conjunto de datos.

```csharp
public Dataset OpenDataset(AbstractPath path, FileGdbOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |
| opciones | FileGdbOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../../../aspose.gis/dataset/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../../aspose.gis/gisexception/) | Error al leer la capa del conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


