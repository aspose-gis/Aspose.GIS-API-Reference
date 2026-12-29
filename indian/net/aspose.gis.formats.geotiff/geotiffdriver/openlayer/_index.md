---
title: "GeoTiffDriver.OpenLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeoTiffDriver मेथड। लेयर को पढ़ने के लिए खोलता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.formats.geotiff/geotiffdriver/openlayer/
---
## OpenLayer(AbstractPath, RasterDriverOptions) {#openlayer_2}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public override RasterLayer OpenLayer(AbstractPath path, RasterDriverOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | RasterDriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक इंस्टेंस [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) का।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| IOException | एक I/O त्रुटि हुई। |
| NotSupportedException | ड्राइवर रास्टर लेयर्स नहीं खोल सकता (देखें [`CanOpenLayers`](../canopenlayers/)). |

### साथ ही देखें

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [RasterDriverOptions](../../../aspose.gis/rasterdriveroptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(string, GeoTiffOptions) {#openlayer_4}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public RasterLayer OpenLayer(string path, GeoTiffOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | GeoTiffOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक इंस्टेंस [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) का।

### साथ ही देखें

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)

---

## OpenLayer(AbstractPath, GeoTiffOptions) {#openlayer_1}

लेयर को पढ़ने के लिए खोलता है।

```csharp
public RasterLayer OpenLayer(AbstractPath path, GeoTiffOptions options)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | GeoTiffOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

एक इंस्टेंस [`RasterLayer`](../../../aspose.gis.raster/rasterlayer/) का।

### साथ ही देखें

* class [RasterLayer](../../../aspose.gis.raster/rasterlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [GeoTiffOptions](../../geotiffoptions/)
* class [GeoTiffDriver](../)
* namespace [Aspose.Gis.Formats.GeoTiff](../../geotiffdriver/)
* assembly [Aspose.GIS](../../../)


