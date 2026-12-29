---
title: "IGeometryCollection.ReplacePolygonsByLines"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Metodo IGeometryCollection. Restituisce i poligoni rappresentati come linee di questa geometria."
type: docs
weight: 40
url: /it/net/aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/
---
## IGeometryCollection.ReplacePolygonsByLines method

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

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


