---
title: "Geometry.CoveredBy"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Bestämmer om denna geometri täcks av en specificerad geometri"
type: docs
weight: 150
url: /sv/net/aspose.gis.geometries/geometry/coveredby/
---
## Geometry.CoveredBy method

Bestämmer om denna geometri täcks av en specificerad geometri.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri är \"rumsligt täckt av\" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om en geometri täcks av en annan i termer av DE-9IM-intersectionsmatrisen. Denna metod är ekvivalent med:

```csharp
other.Covers(this);
```

### Se även

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [Covers](../../igeometry/covers/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


