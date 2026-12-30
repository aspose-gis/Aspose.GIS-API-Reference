---
title: "GeometryCollection.ReplacePolygonsByLines"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método GeometryCollection. Obtiene los polígonos representados como líneas de esta geometría"
type: docs
weight: 190
url: /es/net/aspose.gis.geometries/geometrycollection/replacepolygonsbylines/
---
## GeometryCollection.ReplacePolygonsByLines method

Obtiene los polígonos representados como líneas de esta geometría.

```csharp
public IGeometryCollection ReplacePolygonsByLines()
```

### Valor devuelto

Una geometría que no tiene geometrías de polígonos. Se aplican las siguientes transformaciones: Los polígonos se linealizan (se transforman en LineStrings) y los MultiPolygons se unen en MultiLineStrings.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Ver también

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


