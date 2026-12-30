---
title: "Geometry.Crosses"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Bestämmer om denna geometri och en specificerad geometri korsar varandra"
type: docs
weight: 170
url: /sv/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Bestämmer om denna geometri och en specificerad geometri korsar varandra.

```csharp
public bool Crosses(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri \"rumsligt korsar\" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om geometrier korsar varandra enligt DE-9IM korsningsmatris. Två geometrier korsar varandra om de har vissa men inte alla interiorpunkter gemensamt och dimensionen av korsningen är mindre än dimensionen för minst en av geometrierna. Det vill säga: två [`LineString`](../../linestring/) korsar varandra om de bildar ett 'X', en LineString och en [`Polygon`](../../polygon/) korsar om LineString går igenom interiören av en Polygon. Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM och relationen \"rumsligt korsar\".

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


