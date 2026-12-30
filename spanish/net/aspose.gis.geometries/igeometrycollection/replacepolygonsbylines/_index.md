---
title: "IGeometryCollection.ReplacePolygonsByLines"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometryCollection. Obtiene los polígonos representados como líneas de esta geometría"
type: docs
weight: 40
url: /es/net/aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/
---
## IGeometryCollection.ReplacePolygonsByLines method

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

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


