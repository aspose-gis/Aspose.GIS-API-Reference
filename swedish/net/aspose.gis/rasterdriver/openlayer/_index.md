---
title: "RasterDriver.OpenLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "RasterDriver-metod. Öppnar lagret för läsning"
type: docs
weight: 20
url: /sv/net/aspose.gis/rasterdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_1}

Öppnar lagret för läsning.

```csharp
public abstract RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | RasterDriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna rasterlager (se [`CanOpenLayers`](../canopenlayers/)). |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string) {#openlayer_2}

Öppnar lagret för läsning.

```csharp
public RasterLayer OpenLayer(string path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna rasterlager (se [`CanOpenLayers`](../canopenlayers/)). |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath) {#openlayer}

Öppnar lagret för läsning.

```csharp
public RasterLayer OpenLayer(AbstractPath path)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna rasterlager (se [`CanOpenLayers`](../canopenlayers/)). |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../abstractpath/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, RasterDriverOptions) {#openlayer_3}

Öppnar lagret för läsning.

```csharp
public RasterLayer OpenLayer(string path, RasterDriverOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | RasterDriverOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentException | Options-objektet har en felaktig typ för den här drivrutinen. |
| ArgumentNullException | Sökvägen är `null`. |
| IOException | Ett I/O‑fel inträffade. |
| NotSupportedException | Drivrutin kan inte öppna rasterlager (se [`CanOpenLayers`](../canopenlayers/)). |

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [RasterDriverOptions](../../rasterdriveroptions/)
* class [RasterDriver](../)
* namespace [Aspose.Gis](../../rasterdriver/)
* assembly [Aspose.GIS](../../../)


