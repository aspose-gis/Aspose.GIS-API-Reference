---
title: "Dataset.Open"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Abre el conjunto de datos"
type: docs
weight: 20
url: /es/net/aspose.gis/dataset/open/
---
## Open(string, FileDriver) {#open_3}

Abre el conjunto de datos.

```csharp
public static Dataset Open(string path, FileDriver driver)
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
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver) {#open}

Abre el conjunto de datos.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver)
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
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(string, FileDriver, DriverOptions) {#open_4}

Abre el conjunto de datos.

```csharp
public static Dataset Open(string path, FileDriver driver, DriverOptions options)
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
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(AbstractPath, FileDriver, DriverOptions) {#open_1}

Abre el conjunto de datos.

```csharp
public static Dataset Open(AbstractPath path, FileDriver driver, DriverOptions options)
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
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)

---

## Open(IDbConnection, DatabaseDriver) {#open_2}

Abre el conjunto de datos.

```csharp
public static Dataset Open(IDbConnection connection, DatabaseDriver driver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conexión | IDbConnection | Conexión abierta a la base de datos. |
| controlador | DatabaseDriver | Controlador a usar. |

### Valor devuelto

Una instancia de [`Dataset`](../).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| ArgumentNullException | La ruta es `null`. |
| [GisException](../../gisexception/) | Error al leer el conjunto de datos. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [DatabaseDriver](../../databasedriver/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


