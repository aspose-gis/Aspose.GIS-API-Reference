---
title: "IGeometry.Difference"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometry. Resta una geometría especificada de esta geometría"
type: docs
weight: 170
url: /es/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

Resta una geometría especificada de esta geometría.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría a restar. |

### Valor devuelto

Una geometría que representa la diferencia entre esta geometría y un argumento. La geometría resultante contiene el conjunto de puntos que están presentes en esta geometría pero no en el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | *other* es null. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

### Ver también

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


