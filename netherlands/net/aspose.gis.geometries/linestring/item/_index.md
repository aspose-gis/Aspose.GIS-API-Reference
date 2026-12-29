---
title: "LineString.Item"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "LineString-eigenschap. Haalt of stelt de IPoint in op de opgegeven index"
type: docs
weight: 80
url: /nl/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Haalt of stelt de [`IPoint`](../../ipoint/) in op de opgegeven index.

```csharp
public IPoint this[int index] { get; set; }
```

| Parameter | Beschrijving |
| --- | --- |
| index | De index. |

### Property Value

De [`IPoint`](../../ipoint/).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Index is buiten het bereik. |
| ArgumentNullException | De waarde is `null`. |
| ArgumentException | Punt is leeg. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) van deze geometrie en [SpatialReferenceSystem](../spatialreferencesystem/) van argument zijn beide niet `null` en zijn niet gelijk aan elkaar. |

### Zie ook

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)


