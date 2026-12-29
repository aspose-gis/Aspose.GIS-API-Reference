---
title: "GeometryCollection.ReplacePolygonsByLines"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo GeometryCollection. Ottiene i poligoni rappresentati come linee di questa geometria"
type: docs
weight: 190
url: /it/net/aspose.gis.geometries/geometrycollection/replacepolygonsbylines/
---
## GeometryCollection.ReplacePolygonsByLines method

Ottiene i poligoni rappresentati come linee di questa geometria.

```csharp
public IGeometryCollection ReplacePolygonsByLines()
```

### Valore di ritorno

Una geometria che non contiene geometrie poligonali. Vengono applicate le seguenti trasformazioni: i poligoni sono linearizzati (trasformati in LineString) i MultiPoligoni sono uniti in MultiLineString.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentOutOfRangeException |  |

### Vedi anche

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


