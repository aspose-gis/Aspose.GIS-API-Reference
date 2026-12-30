---
title: "IGeometry.GetBuffer"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry metod. Beräknar ett buffertområde runt denna geometri"
type: docs
weight: 200
url: /sv/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

Beräknar ett buffertområde runt denna geometri.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| avstånd | Double | Bredden på buffertområdet (i Spatial Reference-enheter). |
| quadrantSegments | Int32 | Antal segment som används för att approximera en 90‑gradig kurvatur. Ju större detta tal är, desto bättre blir kurvaproximeringen. Standardvärdet är 30. |

### Returvärde

En geometri som representerar alla punkter som ligger inom ett specificerat avstånd från denna geometri. Resultattypen är antingen [`Null`](../../geometry/null/), [`IPolygon`](../../ipolygon/) eller [`IMultiPolygon`](../../imultipolygon/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentOutOfRangeException | Quadrant segments är mindre än eller lika med 0. |

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


