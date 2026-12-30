---
title: "Dataset.OpenLayer"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Abre la capa con el nombre especificado para lectura"
type: docs
weight: 130
url: /es/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Abre la capa con el nombre especificado para lectura.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | String | Nombre de la capa a abrir. |
| opciones | DriverOptions | Opciones de apertura. |

### Valor devuelto

La capa abierta para lectura.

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
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


