---
title: "Geometry.SpatiallyContains"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Avgör om denna geometri rumsligt innehåller en specificerad geometri"
type: docs
weight: 360
url: /sv/net/aspose.gis.geometries/geometry/spatiallycontains/
---
## Geometry.SpatiallyContains method

Bestämmer om den här geometrin rumsligt innehåller en angiven geometri.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri "rumsligt innehåller" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om en geometri innehåller en annan enligt DE-9IM-skärningsmatrisen. Denna metod är ekvivalent med:

```csharp
other.Within(this);
```

### Se även

* method [Within](../../igeometry/within/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


