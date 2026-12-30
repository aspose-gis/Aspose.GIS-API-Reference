---
title: "EsriAsciiDriver.OpenLayer"
second_title: "Aspose.GIS för .NET API-referens"
description: "EsriAsciiDriver-metod. Öppnar lagret för läsning"
type: docs
weight: 20
url: /sv/net/aspose.gis.formats.esriascii/esriasciidriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

Öppnar lagret för läsning.

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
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
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, EsriAsciiOptions) {#openlayer_4}

Öppnar ett lager för läsning.

```csharp
public RasterLayer OpenLayer(string path, EsriAsciiOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | String | Sökväg till filen. |
| alternativ | EsriAsciiOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, EsriAsciiOptions) {#openlayer_1}

Öppnar ett lager för läsning.

```csharp
public RasterLayer OpenLayer(AbstractPath path, EsriAsciiOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sökväg | AbstractPath | Sökväg till filen. |
| alternativ | EsriAsciiOptions | Drivrutinsspecifika alternativ. |

### Returvärde

En instans av [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/).

### Se även

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [EsriAsciiOptions](../../esriasciioptions/)
* class [EsriAsciiDriver](../)
* namespace [Aspose.Gis.Formats.EsriAscii](../../esriasciidriver/)
* assembly [Aspose.GIS](../../../)


