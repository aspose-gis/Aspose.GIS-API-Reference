---
title: "IGeometry.ReplacePolygonsByLines"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "IGeometry método. Obtiene polígonos representados como líneas de esta geometría"
type: docs
weight: 300
url: /es/net/aspose.gis.geometries/igeometry/replacepolygonsbylines/
---
## IGeometry.ReplacePolygonsByLines method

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

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


