---
title: "IGeometry.Covers"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "IGeometry método. Determina si esta geometría cubre una geometría especificada"
type: docs
weight: 150
url: /es/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría cubre a otra en términos de la matriz de intersección DE-9IM. Una geometría cubre a otra si la geometría contiene cada punto de la otra geometría. Este método es similar a [`SpatiallyContains`](../spatiallycontains/), pero devuelve `true` con más frecuencia, ya que no distingue entre puntos interiores y de frontera. Por lo tanto, si la geometría A se encuentra en la frontera de la geometría B, [`SpatiallyContains`](../spatiallycontains/) devuelve `false`, mientras que este método devuelve `true`. Este método es equivalente a:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Ver también

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


