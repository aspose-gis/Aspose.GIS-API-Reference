---
title: "IGeometry.CoveredBy"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometry. Determina si esta geometría está cubierta por una geometría especificada"
type: docs
weight: 140
url: /es/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría está cubierta por otra en términos de la matriz de intersección DE-9IM. Este método es equivalente a:

```csharp
other.Covers(this);
```

### Ver también

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


