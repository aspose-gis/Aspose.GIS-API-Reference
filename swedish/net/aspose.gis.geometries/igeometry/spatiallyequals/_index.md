---
title: "IGeometry.SpatiallyEquals"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry metod. Avgör om denna geometri är spatialt lika med en specificerad geometri"
type: docs
weight: 320
url: /sv/net/aspose.gis.geometries/igeometry/spatiallyequals/
---
## IGeometry.SpatiallyEquals method

Bestämmer om den här geometrin är rumsligt lika med en angiven geometri.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri "rumsligt är lika med" den specificerade geometrin. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar likhet i termer av DE-9IM-intersectionsmatris. Den beror inte på komponenternas ordning (t.ex. ordning av inre ringar i polygon), Z- och M‑värden. I grund och botten testar den att två geometrier upptar samma "utrymme" när de projiceras på ett tvådimensionellt rum. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "T*F**FFF*");
```

Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM.

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


