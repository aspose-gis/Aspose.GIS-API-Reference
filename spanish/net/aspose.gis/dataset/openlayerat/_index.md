---
title: "Dataset.OpenLayerAt"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Dataset. Abre la capa en el índice especificado para lectura"
type: docs
weight: 140
url: /es/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Abre la capa en el índice especificado para lectura.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| índice | Int32 | Índice de la capa a abrir. |
| opciones | DriverOptions | Opciones de apertura. |

### Valor devuelto

La capa abierta para lectura.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este conjunto de datos. |
| ArgumentOutOfRangeException | El índice está fuera de rango |
| ArgumentException | El objeto Options tiene un tipo incorrecto para este conjunto de datos. |
| [GisException](../../gisexception/) | Error al leer la característica de la capa. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)


