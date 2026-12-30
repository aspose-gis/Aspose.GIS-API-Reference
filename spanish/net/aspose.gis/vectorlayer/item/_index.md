---
title: "VectorLayer.Item"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad VectorLayer. Obtiene el Feature en el índice especificado."
type: docs
weight: 70
url: /es/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Obtiene el [`Feature`](../../feature/) en el índice especificado.

```csharp
public virtual Feature this[int index] { get; }
```

| Parámetro | Descripción |
| --- | --- |
| índice | El índice de la feature. |

### Property Value

El [`Feature`](../../feature/).

### Excepciones

| excepción | condición |
| --- | --- |
| InvalidOperationException | se lanza si la capa se abre solo para escritura. |
| ArgumentOutOfRangeException | El índice está fuera de rango. |
| [GisException](../../gisexception/) | Error al leer la entidad del archivo. |
| IOException | Ocurrió un error de E/S. |

### Ver también

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


