---
title: "Dataset.EditLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Abre la capa con el nombre especificado para editarla"
type: docs
weight: 90
url: /es/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

Abre la capa con el nombre especificado para edición.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre de la capa a editar. |
| opciones | DriverOptions | Opciones de apertura. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial para nuevas geometrías. |

### Valor devuelto

La capa abierta para edición.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | La capa con el nombre especificado no existe; el objeto Options tiene un tipo incorrecto para este conjunto de datos. |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este conjunto de datos. |
| ArgumentNullException | El nombre es `null`. |
| [GisException](../../gisexception/) | Error al leer la característica de la capa. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


