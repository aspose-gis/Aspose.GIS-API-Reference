---
title: "SpatialReferenceSystem.GetAxis"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "SpatialReferenceSystem method. Obtener eje que describe la dimensión"
type: docs
weight: 200
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/
---
## SpatialReferenceSystem.GetAxis method

Obtén [`Axis`](../../axis/) que describe la dimensión.

```csharp
public abstract Axis GetAxis(int dimension)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dimensión | Int32 | Número de dimensión. |

### Valor devuelto

Eje que describe la dimensión.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException | *dimensión* es menor que 0 o mayor o igual a [`DimensionsCount`](../dimensionscount/) |

### Ver también

* class [Axis](../../axis/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


