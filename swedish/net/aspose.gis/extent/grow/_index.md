---
title: "Extent.Grow"
second_title: "Aspose.GIS för .NET API-referens"
description: "Extent-metod. Utökar detta omfång så att det inkluderar argumentet"
type: docs
weight: 160
url: /sv/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Utökar denna utbredning så att den inkluderar argumentet.

```csharp
public void Grow(Extent extent)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| utbredning | Utbredning | Annat omfång. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta extent och argumentet är båda inte `null` och inte lika med varandra. |

## Anmärkningar

Om [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta SRS är `null` så uppdateras det med SRS från argumentet.

### Se även

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Utökar denna utbredning så att den inkluderar den angivna punkten.

```csharp
public void Grow(double x, double y)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | X-koordinat att inkludera. |
| y | Double | Y-koordinat att inkludera. |

### Se även

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


