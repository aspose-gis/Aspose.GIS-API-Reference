---
title: "Geometry.Touches"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Avgör om denna geometri och en specificerad geometri rör varandra"
type: docs
weight: 430
url: /sv/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Bestämmer om den här geometrin och en angiven geometri rör vid varandra.

```csharp
public bool Touches(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri "spatially touches" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om geometrier berör varandra i enlighet med DE-9IM-intersectionsmatrisen. Två geometrier berör varandra om de har minst en gemensam gränspunkt, men inga interiorpunkter. Det vill säga: två [`LineString`](../../linestring/)r berör varandra om de delar ett ändpunkt, men delar inte ett segment, två polygoner berör varandra om de delar en del av den yttre eller inre ringen, men deras interiörer överlappar inte. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM och relationen "spatially touches".

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


