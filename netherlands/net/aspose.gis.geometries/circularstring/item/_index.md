---
title: "CircularString.Item"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "CircularString eigenschap. Haalt of stelt de IPoint op de opgegeven index in"
type: docs
weight: 90
url: /nl/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)


