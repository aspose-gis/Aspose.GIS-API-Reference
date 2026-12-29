---
title: "ShapefileDriver.EditLayer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "ShapefileDriver मेथड। संपादन के लिए एक लेयर खोलता है"
type: docs
weight: 50
url: /hi/net/aspose.gis.formats.shapefile/shapefiledriver/editlayer/
---
## EditLayer(AbstractPath, DriverOptions) {#editlayer}

लेयर को संपादन के लिए खोलता है।

```csharp
public override VectorLayer EditLayer(AbstractPath path, DriverOptions options = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | DriverOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentException | Options ऑब्जेक्ट का इस ड्राइवर के लिए प्रकार गलत है। |
| ArgumentNullException | पाथ `null` है। |
| [GisException](../../../aspose.gis/gisexception/) | फ़ाइल से फीचर पढ़ने में त्रुटि। |
| IOException | एक I/O त्रुटि हुई। |

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [DriverOptions](../../../aspose.gis/driveroptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(string, ShapefileOptions) {#editlayer_3}

लेयर को संपादन के लिए खोलता है।

```csharp
public VectorLayer EditLayer(string path, ShapefileOptions options = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | String | फ़ाइल का पाथ। |
| विकल्प | ShapefileOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)

---

## EditLayer(AbstractPath, ShapefileOptions) {#editlayer_1}

लेयर को संपादन के लिए खोलता है।

```csharp
public VectorLayer EditLayer(AbstractPath path, ShapefileOptions options = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पाथ | AbstractPath | फ़ाइल का पाथ। |
| विकल्प | ShapefileOptions | ड्राइवर-विशिष्ट विकल्प। |

### रिटर्न वैल्यू

[`VectorLayer`](../../../aspose.gis/vectorlayer/) का एक उदाहरण।

### साथ ही देखें

* class [VectorLayer](../../../aspose.gis/vectorlayer/)
* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [ShapefileOptions](../../shapefileoptions/)
* class [ShapefileDriver](../)
* namespace [Aspose.Gis.Formats.Shapefile](../../shapefiledriver/)
* assembly [Aspose.GIS](../../../)


