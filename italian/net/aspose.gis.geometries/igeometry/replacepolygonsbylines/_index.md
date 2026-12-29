---
title: "IGeometry.ReplacePolygonsByLines"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "IGeometry method. Ottiene i poligoni rappresentati come linee di questa geometria"
type: docs
weight: 300
url: /it/net/aspose.gis.geometries/igeometry/replacepolygonsbylines/
---
## IGeometry.ReplacePolygonsByLines method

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

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


