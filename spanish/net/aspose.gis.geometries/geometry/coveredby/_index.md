---
title: "Geometry.CoveredBy"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de Geometry. Determina si esta geometría está cubierta por una geometría especificada"
type: docs
weight: 150
url: /es/net/aspose.gis.geometries/geometry/coveredby/
---
## Geometry.CoveredBy method

Determina si esta geometría está cubierta por una geometría especificada.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría está "cubierta espacialmente" por otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría está cubierta por otra en términos de la matriz de intersección DE-9IM. Este método es equivalente a:

```csharp
other.Covers(this);
```

### Ver también

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


