---
title: "GeometryCollection.Add"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeometryCollection-metod. Lägger till den angivna geometrin i samlingen"
type: docs
weight: 110
url: /sv/net/aspose.gis.geometries/geometrycollection/add/
---
## GeometryCollection.Add method

Lägger till den angivna geometrin i samlingen.

```csharp
public void Add(IGeometry geometry)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| geometri | IGeometry | Geometrin att lägga till. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | Samlingen accepterar inte geometrier av denna typ. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för denna geometri och [`SpatialReferenceSystem`](../spatialreferencesystem/) för argumentet är båda inte `null` och är inte lika varandra. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


