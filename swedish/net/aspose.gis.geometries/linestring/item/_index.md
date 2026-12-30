---
title: "LineString.Item"
second_title: "Aspose.GIS för .NET API-referens"
description: "LineString egenskap. Hämtar eller anger IPoint vid det angivna indexet"
type: docs
weight: 80
url: /sv/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Hämtar eller anger [`IPoint`](../../ipoint/) vid det angivna indexet.

```csharp
public IPoint this[int index] { get; set; }
```

| Parameter | Beskrivning |
| --- | --- |
| index | Indexet. |

### Property Value

Den [`IPoint`](../../ipoint/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Indexet är utanför intervallet. |
| ArgumentNullException | Värdet är `null`. |
| ArgumentException | Punkten är tom. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för denna geometri och [`SpatialReferenceSystem`](../spatialreferencesystem/) för argumentet är båda inte `null` och är inte lika varandra. |

### Se även

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


