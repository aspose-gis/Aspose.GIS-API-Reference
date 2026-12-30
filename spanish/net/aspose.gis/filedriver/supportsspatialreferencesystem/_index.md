---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método FileDriver. Determina si el sistema de referencia espacial especificado es compatible con el controlador"
type: docs
weight: 100
url: /es/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

Determina si el sistema de referencia espacial especificado es compatible con el controlador.

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Valor booleano que indica si el sistema de referencia espacial especificado es compatible con el controlador. `null` se considera compatible con cualquier controlador.

## Observaciones

Si el sistema de referencia espacial no es compatible y lo pasa al método [`CreateLayer`](../createlayer/), se lanzará una NotSupportedException.

### Ver también

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


