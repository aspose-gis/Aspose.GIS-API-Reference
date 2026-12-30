---
title: "Geometry.ReplacePolygonsByLines"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Obtiene polígonos representados como líneas de esta geometría"
type: docs
weight: 310
url: /es/net/aspose.gis.geometries/geometry/replacepolygonsbylines/
---
## Geometry.ReplacePolygonsByLines method

Obtiene los polígonos representados como líneas de esta geometría.

```csharp
public IGeometry ReplacePolygonsByLines()
```

### Valor devuelto

Una geometría que no tiene geometrías de polígonos. Se aplican las siguientes transformaciones: Los polígonos se linealizan (se transforman en LineStrings) y los MultiPolygons se unen en MultiLineStrings.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


