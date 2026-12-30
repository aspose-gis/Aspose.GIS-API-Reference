---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer-metod. Söker efter ett Feature-index enligt villkoret"
type: docs
weight: 140
url: /sv/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Söker efter ett [`Feature`](../../feature/) index enligt villkoret.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| match | Func`2 | Predikat för sökning. |

### Returvärde

Det nollbaserade indexet för den första förekomsten av ett [`Feature`](../../feature/) som matchar de villkor som definieras av *match*, om det hittas; annars -1.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Om predikat är null. |

### Se även

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


