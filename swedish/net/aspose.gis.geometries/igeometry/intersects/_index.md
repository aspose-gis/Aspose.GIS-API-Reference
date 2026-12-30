---
title: "IGeometry.Intersects"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry-metod. Avgör om denna geometri skär en specificerad utbredning"
type: docs
weight: 270
url: /sv/net/aspose.gis.geometries/igeometry/intersects/
---
## Intersects(Extent) {#intersects}

Bestämmer om den här geometrin skär en angiven omfattning.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utbredning | Utbredning | Omfånget. |

### Returvärde

`true` om denna geometri skär omfånget; `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |

### Se även

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bestämmer om den här geometrin och en angiven geometri skär varandra.

```csharp
public bool Intersects(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri. |

### Returvärde

`true` om denna geometri \"rumsligt skär\" en annan geometri. `false` annars.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

## Anmärkningar

Denna metod är ekvivalent med:

```csharp
!this.Disjoint(other);
```

Detta är negationen av [`Disjoint`](../disjoint/). Se [`Disjoint`](../disjoint/) för mer detaljer.

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


