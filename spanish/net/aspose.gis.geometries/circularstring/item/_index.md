---
title: "CircularString.Item"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "CircularString propiedad. Obtiene o establece el IPoint en el índice especificado"
type: docs
weight: 90
url: /es/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

Obtiene o establece el [`IPoint`](../../ipoint/) en el índice especificado.

```csharp
public IPoint this[int index] { get; set; }
```

| Parámetro | Descripción |
| --- | --- |
| índice | El índice. |

### Property Value

El [`IPoint`](../../ipoint/).

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | El índice está fuera de rango. |
| ArgumentNullException | El valor es `null`. |
| ArgumentException | El punto está vacío. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de esta geometría y [`SpatialReferenceSystem`](../spatialreferencesystem/) del argumento no son `null` y no son iguales entre sí.` |

### Ver también

* interface [IPoint](../../ipoint/)
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


