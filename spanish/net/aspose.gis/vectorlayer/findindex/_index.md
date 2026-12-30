---
title: "VectorLayer.FindIndex"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método VectorLayer. Busca el índice de una Feature según la condición"
type: docs
weight: 140
url: /es/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Buscando el índice de una [`Feature`](../../feature/) según la condición.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| coincidencia | Func`2 | Predicado para búsqueda. |

### Valor devuelto

El índice basado en cero de la primera aparición de un [`Feature`](../../feature/) que coincide con las condiciones definidas por *match*, si se encuentra; de lo contrario, -1.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | Si el predicado es nulo. |

### Ver también

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


