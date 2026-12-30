---
title: "Gränssnitt IGeometryCollection"
second_title: "Aspose.GIS för .NET API-referens"
description: "Aspose.Gis.Geometries.IGeometryCollection-gränssnitt. En IGeometryCollection är en IGeometry som är en samling av en eller flera geometrier."
type: docs
weight: 2790
url: /sv/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

En `IGeometryCollection` är en [`IGeometry`](../igeometry/) som är en samling av en eller flera geometrier.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Hämtar antalet geometrier i denna samling. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Hämtar en [`IGeometry`](../igeometry/) på det angivna indexet. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Hittar en punkt som garanterat ligger på en av ytorna i denna samling. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Hämtar polygoner som representeras som linjer i den här geometrin. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Hämtar en redigerbar kopia av den här geometrin. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med standard `tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Hämtar en ungefärlig eller ekvivalent icke-kurvversion av denna geometri med den angivna `tolerance`. |

### Se även

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)


