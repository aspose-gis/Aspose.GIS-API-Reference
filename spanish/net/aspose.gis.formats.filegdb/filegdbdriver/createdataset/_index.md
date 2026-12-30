---
title: "FileGdbDriver.CreateDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileGdbDriver. Crea un conjunto de datos"
type: docs
weight: 50
url: /es/net/aspose.gis.formats.filegdb/filegdbdriver/createdataset/
---
## CreateDataset(string, FileGdbOptions) {#createdataset_5}

Crea un conjunto de datos.

```csharp
public Dataset CreateDataset(string path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crea un conjunto de datos.

```csharp
public override Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, FileGdbOptions) {#createdataset_2}

Crea un conjunto de datos.

```csharp
public Dataset CreateDataset(AbstractPath path, FileGdbOptions options)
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
| [GisException](../../../aspose.gis/gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../../../aspose.gis/filedriver/canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../../aspose.gis/dataset/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [FileGdbOptions](../../filegdboptions/)
* class [FileGdbDriver](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbdriver/)
* assembly [Aspose.GIS](../../../)


