---
title: "Geometry.Disjoint"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Avgör om denna geometri är disjunkt från en specificerad geometri"
type: docs
weight: 190
url: /sv/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Bestämmer om denna geometri är disjunkt från en specificerad geometri.

```csharp
public bool Disjoint(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri "rumsligt disjunkt" från en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om geometrier är disjunkta enligt DE-9IM-skärningsmatrisen. I grund och botten testar den att två geometrier inte har några gemensamma punkter. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "FF*FF****");
```

Se OpenGIS Simple Features Specification för mer detaljer om DE-9IM.

### Se även

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


