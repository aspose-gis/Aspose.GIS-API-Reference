---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Avgör om denna geometri överlappar med en specificerad geometri"
type: docs
weight: 290
url: /sv/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

Bestämmer om den här geometrin överlappar med en angiven geometri.

```csharp
public bool Overlaps(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri \"spatially overlaps\" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om geometrier överlappar enligt DE-9IM-intersectionsmatrisen. Två geometrier överlappar om de har vissa, men inte alla, inre punkter gemensamt och skärningen av geometrierna har samma dimension som geometrierna själva. För två Point-geometrier eller två Surface-geometrier är denna metod ekvivalent med:

```csharp
this.Relate(other, "T*T***T**");
```

För två Line-geometrier är denna metod ekvivalent med:

```csharp
this.Relate(other, "1*T***T**");
```

För två geometrier med olika [`Dimension`](../../igeometry/dimension/) returnerar denna metod alltid `false`. Se OpenGIS Simple Features Specification för mer information om DE-9IM och relationen \"spatially overlaps\".

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


