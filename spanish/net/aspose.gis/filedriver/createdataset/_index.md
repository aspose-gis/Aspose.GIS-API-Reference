---
title: "FileDriver.CreateDataset"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Crea un conjunto de datos."
type: docs
weight: 50
url: /es/net/aspose.gis/filedriver/createdataset/
---
## CreateDataset(string) {#createdataset_2}

Crea un conjunto de datos.

```csharp
public Dataset CreateDataset(string path)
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
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../dataset/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath) {#createdataset}

Crea un conjunto de datos.

```csharp
public Dataset CreateDataset(AbstractPath path)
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
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(string, DriverOptions) {#createdataset_3}

Crea un conjunto de datos.

```csharp
public Dataset CreateDataset(string path, DriverOptions options)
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
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../dataset/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## CreateDataset(AbstractPath, DriverOptions) {#createdataset_1}

Crea un conjunto de datos.

```csharp
public virtual Dataset CreateDataset(AbstractPath path, DriverOptions options)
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
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos (ver [`CanOpenDatasets`](../canopendatasets/)). |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [Dataset](../../dataset/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


