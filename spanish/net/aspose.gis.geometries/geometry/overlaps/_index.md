---
title: "Geometry.Overlaps"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría se superpone con una geometría especificada"
type: docs
weight: 290
url: /es/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Determina si esta geometría se superpone con una geometría especificada.

```csharp
public bool Overlaps(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría "se superpone espacialmente" con otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si las geometrías se superponen según la matriz de intersección DE-9IM. Dos geometrías se superponen si comparten algunos, pero no todos, los puntos interiores y la intersección de las geometrías tiene la misma dimensión que las propias geometrías. Para dos geometrías Point o dos geometrías Surface este método es equivalente a:

```csharp
this.Relate(other, "T*T***T**");
```

Para dos geometrías Line este método es equivalente a:

```csharp
this.Relate(other, "1*T***T**");
```

Para dos geometrías con una [`Dimension`](../../igeometry/dimension/) no igual, este método siempre devuelve `false`. Consulte la OpenGIS Simple Features Specification para más detalles sobre la matriz DE-9IM y la relación "se superpone espacialmente".

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


