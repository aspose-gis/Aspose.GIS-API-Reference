---
title: "LineString.Item"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Propiedad LineString. Obtiene o establece el IPoint en el índice especificado"
type: docs
weight: 80
url: /es/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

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
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


