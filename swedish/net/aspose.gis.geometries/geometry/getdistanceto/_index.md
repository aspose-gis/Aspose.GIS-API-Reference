---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri."
type: docs
weight: 240
url: /sv/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Beräknar det minsta avståndet mellan denna geometri och en specificerad geometri.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri att beräkna avstånd till. |

### Returvärde

Om båda geometrierna inte är [`IsEmpty`](../isempty/) - ett avstånd mellan de närmaste punkterna i geometrierna. Om minst en geometri är tom returneras -1.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


