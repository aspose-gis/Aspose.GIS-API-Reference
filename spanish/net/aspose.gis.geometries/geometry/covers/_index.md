---
title: "Geometry.Covers"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría cubre una geometría especificada"
type: docs
weight: 160
url: /es/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Determina si esta geometría cubre una geometría especificada.

```csharp
public bool Covers(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría \"espacialmente cubre\" otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría cubre a otra en términos de la matriz de intersección DE-9IM. Una geometría cubre a otra si contiene cada punto de la otra geometría. Este método es similar a [`SpatiallyContains`](../../igeometry/spatiallycontains/), pero devuelve `true` con más frecuencia, ya que no distingue entre puntos interiores y de frontera. Por lo tanto, si la geometría A se encuentra en la frontera de la geometría B, [`SpatiallyContains`](../../igeometry/spatiallycontains/) devuelve `false`, mientras que este método devuelve `true`. Este método es equivalente a:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Ver también

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


