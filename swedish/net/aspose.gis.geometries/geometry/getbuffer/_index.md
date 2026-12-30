---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Beräknar ett buffertområde runt denna geometri"
type: docs
weight: 210
url: /sv/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

Beräknar ett buffertområde runt denna geometri.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| avstånd | Double | Bredden på buffertområdet. |
| quadrantSegments | Int32 | Antal segment som används för att approximera en 90‑gradig kurvatur. Ju större detta tal är, desto bättre blir kurvaproximeringen. Standardvärdet är 30. |

### Returvärde

En geometri som representerar alla punkter som ligger inom ett specificerat avstånd från denna geometri. Resultattypen är antingen [`Null`](../null/), [`IPolygon`](../../ipolygon/) eller [`IMultiPolygon`](../../imultipolygon/).

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | Denna geometri är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentOutOfRangeException | Quadrant segments är mindre än eller lika med 0. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


