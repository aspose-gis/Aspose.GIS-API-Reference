---
title: "IGeometry.SpatiallyContains"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometry. Determina si esta geometría contiene espacialmente una geometría especificada"
type: docs
weight: 310
url: /es/net/aspose.gis.geometries/igeometry/spatiallycontains/
---
## IGeometry.SpatiallyContains method

Determina si esta geometría contiene espacialmente una geometría especificada.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría "contiene espacialmente" otra geometría. `false` en caso contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si una geometría contiene a otra en términos de la matriz de intersección DE-9IM. Este método es equivalente a:

```csharp
other.Within(this);
```

### Ver también

* method [Within](../within/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


