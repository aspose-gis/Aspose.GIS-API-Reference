---
title: "Geometry.ReplacePolygonsByLines"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo Geometry. Ottiene i poligoni rappresentati come linee di questa geometria"
type: docs
weight: 310
url: /it/net/aspose.gis.geometries/geometry/replacepolygonsbylines/
---
## Geometry.ReplacePolygonsByLines method

Ottiene i poligoni rappresentati come linee di questa geometria.

```csharp
public IGeometry ReplacePolygonsByLines()
```

### Valore di ritorno

Una geometria che non contiene geometrie poligonali. Vengono applicate le seguenti trasformazioni: i poligoni sono linearizzati (trasformati in LineString) i MultiPoligoni sono uniti in MultiLineString.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Vedi anche

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


