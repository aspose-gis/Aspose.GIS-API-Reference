---
title: "VectorLayer.FindIndex"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "VectorLayer-methode. Zoeken naar een Feature-index volgens de voorwaarde"
type: docs
weight: 140
url: /nl/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Zoeken naar een [`Feature`](../../feature/) index volgens de voorwaarde.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| match | Func`2 | Predicate voor zoeken. |

### Retourwaarde

De nulgebaseerde index van het eerste voorkomen van een [`Feature`](../../feature/) dat voldoet aan de voorwaarden gedefinieerd door *match*, indien gevonden; anders -1.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentNullException | Als predicate null is. |

### Zie ook

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


