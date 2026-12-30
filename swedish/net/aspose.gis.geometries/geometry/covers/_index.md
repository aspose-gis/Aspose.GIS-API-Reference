---
title: "Geometry.Covers"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry metod. Avgör om denna geometri täcker en specificerad geometri"
type: docs
weight: 160
url: /sv/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Bestämmer om denna geometri täcker en specificerad geometri.

```csharp
public bool Covers(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri "rumsligt täcker" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om en geometri täcker en annan i termer av DE-9IM-intersectionsmatris. En geometri täcker en annan om geometrin innehåller varje punkt i den andra geometrin. Denna metod liknar [`SpatiallyContains`](../../igeometry/spatiallycontains/), men returnerar `true` oftare, eftersom den inte skiljer på inre och gränspunkter. Så om geometri A ligger på gränsen av geometri B, returnerar [`SpatiallyContains`](../../igeometry/spatiallycontains/) `false`, medan denna metod returnerar `true`. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Se även

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


