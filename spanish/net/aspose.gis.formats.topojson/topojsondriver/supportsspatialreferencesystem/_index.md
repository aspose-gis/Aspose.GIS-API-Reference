---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de TopoJsonDriver. Determina si el sistema de referencia espacial especificado es compatible con el controlador"
type: docs
weight: 60
url: /es/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

Determina si el sistema de referencia espacial especificado es compatible con el controlador.

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | Sistema de referencia espacial. |

### Valor devuelto

Valor booleano, que indica si el sistema de referencia espacial especificado es compatible con el controlador.

## Observaciones

Para TopoJSON, el único sistema de referencia espacial compatible es 'null', ya que no hay forma de almacenar información del sistema de referencia espacial en un archivo TopoJSON y la especificación de TopoJSON no especifica cuál es el sistema de referencia espacial de las geometrías en un archivo TopoJSON.

### Ver también

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


