---
title: "FileDriver.EditLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Abre una capa para editar."
type: docs
weight: 70
url: /es/net/aspose.gis/filedriver/editlayer/
---
## EditLayer(string, DriverOptions) {#editlayer_1}

Abre una capa para edición.

```csharp
public VectorLayer EditLayer(string path, DriverOptions options = null)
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

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, DriverOptions) {#editlayer}

Abre una capa para edición.

```csharp
public virtual VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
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
| NotSupportedException | El controlador no puede editar capas. |
| IOException | Ocurrió un error de E/S. |

## Observaciones

El controlador crea una capa interna con todas las entidades. Pero tenemos la opción de usar espacio en disco en lugar de RAM. Existen controladores para un uso más óptimo de los recursos (ver la documentación específica del controlador). Además, el controlador puede editar una capa si puede crear y abrir las capas.

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [AbstractPath](../../abstractpath/)
* class [DriverOptions](../../driveroptions/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


