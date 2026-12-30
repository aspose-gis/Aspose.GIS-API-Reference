---
title: "Extent.Intersects"
second_title: "Aspose.GIS för .NET API-referens"
description: "Extent‑metod. Avgör om detta extent intersectar argumentet"
type: docs
weight: 190
url: /sv/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Bestämmer om denna utbredning skär med argumentet.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utbredning | Utbredning | Ett annat extent. |

### Returvärde

Värde som indikerar om detta extent intersectar argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta extent och argumentet är båda inte `null` och inte lika med varandra. |

### Se även

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bestämmer om denna utbredning skär med argumentet.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| geometri | IGeometry | En geometri för att testa skärning |

### Returvärde

Värde som indikerar om detta extent intersectar argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta extent och argumentet är båda inte `null` och inte lika med varandra. |

### Se även

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


