---
title: "Dataset.Create"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Crea un conjunto de datos"
type: docs
weight: 10
url: /es/net/aspose.gis/dataset/create/
---
## Create(string, FileDriver) {#create_2}

Crea un conjunto de datos.

```csharp
public static Dataset Create(string path, FileDriver driver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al conjunto de datos. |
| controlador | FileDriver | Controlador a usar. |

### Valor devuelto

Una instancia de [`Dataset`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos. |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver) {#create}

Crea un conjunto de datos.

```csharp
public static Dataset Create(AbstractPath path, FileDriver driver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |
| controlador | FileDriver | Controlador a usar. |

### Valor devuelto

Una instancia de [`Dataset`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos. |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(string, FileDriver, DriverOptions) {#create_3}

Crea un conjunto de datos.

```csharp
public static Dataset Create(string path, FileDriver driver, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | String | Ruta al conjunto de datos. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos. |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Create(AbstractPath, FileDriver, DriverOptions) {#create_1}

Crea un conjunto de datos.

```csharp
public static Dataset Create(AbstractPath path, FileDriver driver, DriverOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| ruta | AbstractPath | Ruta al conjunto de datos. |
| controlador | FileDriver | Controlador a usar. |
| opciones | DriverOptions | Opciones específicas del controlador. |

### Valor devuelto

Una instancia de [`Dataset`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al crear el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El controlador no puede abrir conjuntos de datos. |
| InvalidOperationException | El conjunto de datos ya existe. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


