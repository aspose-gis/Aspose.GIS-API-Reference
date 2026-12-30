---
title: "IGeometry.Covers"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry metod. Avgör om denna geometri täcker en specificerad geometri"
type: docs
weight: 150
url: /sv/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod testar om en geometri täcker en annan med avseende på DE-9IM-intersectionsmatrisen. En geometri täcker en annan om geometrin innehåller varje punkt i den andra geometrin. Denna metod liknar [`SpatiallyContains`](../spatiallycontains/), men returnerar `true` oftare, eftersom den inte skiljer mellan inre och gränspunkter. Så, om geometri A ligger på gränsen av geometri B, returnerar [`SpatiallyContains`](../spatiallycontains/) `false`, medan denna metod returnerar `true`. Denna metod är ekvivalent med:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Se även

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


