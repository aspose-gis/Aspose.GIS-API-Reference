---
title: "VectorLayer.NearestTo"
second_title: "Aspose.GIS för .NET API-referens"
description: "VectorLayer-metod. Hämtar den närmaste feature till den angivna koordinaten"
type: docs
weight: 170
url: /sv/net/aspose.gis/vectorlayer/nearestto/
---
## NearestTo(double, double) {#nearestto_1}

Hämtar det närmaste objektet till den angivna koordinaten.

```csharp
public Feature NearestTo(double x, double y)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | Double | X för koordinaten. |
| y | Double | Y för koordinaten. |

### Returvärde

Den närmaste feature till den angivna koordinaten.

### Se även

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## NearestTo(IPoint) {#nearestto}

Hämtar det närmaste objektet till den angivna punkten.

```csharp
public Feature NearestTo(IPoint point)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| punkt | IPoint | Punkten. |

### Returvärde

Den närmaste feature till den angivna punkten.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Punkt är `null`. |
| ArgumentException | Punkt är tom eller ogiltig. |

### Se även

* class [Feature](../../feature/)
* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)


