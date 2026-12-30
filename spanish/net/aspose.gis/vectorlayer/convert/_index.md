---
title: "VectorLayer.Convert"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Convierte una capa a un formato diferente."
type: docs
weight: 220
url: /es/net/aspose.gis/vectorlayer/convert/
---
## Convert(string, FileDriver, string, FileDriver) {#convert_2}

Convierte una capa a un formato diferente.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sourcePath | String | Ruta a la capa que será convertida. |
| sourceDriver | FileDriver | El controlador de formato para la capa de origen. |
| destinationPath | String | Ruta a la capa que será creada como resultado de la conversión. |
| destinationDriver | FileDriver | El controlador de formato para la capa de destino. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Alguna de las rutas es `null`. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver) {#convert}

Convierte una capa a un formato diferente.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sourcePath | AbstractPath | Ruta a la capa que será convertida. |
| sourceDriver | FileDriver | El controlador de formato para la capa de origen. |
| destinationPath | AbstractPath | Ruta a la capa que será creada como resultado de la conversión. |
| destinationDriver | FileDriver | El controlador de formato para la capa de destino. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Alguna de las rutas es `null`. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(string, FileDriver, string, FileDriver, ConversionOptions) {#convert_3}

Convierte una capa a un formato diferente.

```csharp
public static void Convert(string sourcePath, FileDriver sourceDriver, string destinationPath, 
    FileDriver destinationDriver, ConversionOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sourcePath | String | Ruta a la capa que será convertida. |
| sourceDriver | FileDriver | El controlador de formato para la capa de origen. |
| destinationPath | String | Ruta a la capa que será creada como resultado de la conversión. |
| destinationDriver | FileDriver | El controlador de formato para la capa de destino. |
| opciones | ConversionOptions | Opciones para el procedimiento de conversión. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Alguna de las rutas es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial especificado en *options* no es compatible con *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformación de la geometría de las características del sistema de referencia espacial de origen al sistema de referencia espacial de destino falló. |

### Ver también

* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Convert(AbstractPath, FileDriver, AbstractPath, FileDriver, ConversionOptions) {#convert_1}

Convierte una capa a un formato diferente.

```csharp
public static void Convert(AbstractPath sourcePath, FileDriver sourceDriver, 
    AbstractPath destinationPath, FileDriver destinationDriver, ConversionOptions options)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| sourcePath | AbstractPath | Ruta a la capa que será convertida. |
| sourceDriver | FileDriver | El controlador de formato para la capa de origen. |
| destinationPath | AbstractPath | Ruta a la capa que será creada como resultado de la conversión. |
| destinationDriver | FileDriver | El controlador de formato para la capa de destino. |
| opciones | ConversionOptions | Opciones para el procedimiento de conversión. |

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Alguna de las rutas es `null`. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este controlador. |
| [GisException](../../gisexception/) | Error al leer o escribir la característica desde/hacia el archivo. |
| IOException | Ocurrió un error de E/S. |
| NotSupportedException | El sistema de referencia espacial especificado en *options* no es compatible con *destinationDriver*. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformación de la geometría de las características del sistema de referencia espacial de origen al sistema de referencia espacial de destino falló. |

### Ver también

* class [AbstractPath](../../abstractpath/)
* class [FileDriver](../../filedriver/)
* class [ConversionOptions](../../conversionoptions/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


