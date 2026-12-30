---
title: "VectorLayer.Add"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer‑metod. Lägger till ett nytt objekt i lagret om det stöds av VectorLayers Driver."
type: docs
weight: 80
url: /sv/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

Lägger till ett nytt objekt i lagret, om det stöds av [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| feature | Feature | Objektet som ska läggas till. |

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | kastas om lagret är skrivskyddat. |

### Se även

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

Lägger till ett nytt objekt med den angivna stilen i lagret, om det stöds av [`VectorLayer`](../)'s [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| feature | Feature | Objektet som ska läggas till. |
| style | IFeatureStyle | Objektstilen. Använd `null` för att ange att stilen saknas. |

### Undantag

| undantag | villkor |
| --- | --- |
| InvalidOperationException | kastas om lagret inte stödjer stilar eller om lagret är skrivskyddat. |
| InvalidOperationException | kastas om de redigerbara lagren inte stödjer stilar. |
| ArgumentException | kastas om stilen inte matchar drivrutinens typ. |

### Se även

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


