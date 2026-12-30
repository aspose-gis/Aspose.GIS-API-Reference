---
title: "Geometry.SpatiallyEquals"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría es espacialmente igual a una geometría especificada"
type: docs
weight: 370
url: /es/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

Determina si esta geometría es espacialmente igual a una geometría especificada.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría \"espacialmente igual\" a la geometría especificada. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba la igualdad en términos de la matriz de intersección DE-9IM. No depende del orden de los componentes (p. ej., orden de los anillos interiores en un polígono), valores Z y M. Básicamente, verifica que dos geometrías ocupen el mismo \"espacio\" cuando se proyectan en un espacio bidimensional. Este método es equivalente a:

```csharp
this.Relate(other, "T*F**FFF*");
```

Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre DE-9IM.

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


