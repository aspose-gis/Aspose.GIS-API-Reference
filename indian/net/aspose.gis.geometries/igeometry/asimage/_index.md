---
title: "IGeometry.AsImage"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि. इस ज्यामिति को एक छवि प्रतिनिधित्व में निर्यात करें"
type: docs
weight: 110
url: /hi/net/aspose.gis.geometries/igeometry/asimage/
---
## AsImage(AbstractPath, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_1}

इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है।

```csharp
public void AsImage(AbstractPath outputPath, Measurement width, Measurement height, 
    Renderer renderer, VectorSymbolizer symbolizer = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| outputPath | AbstractPath | आउटपुट छवि का पथ। |
| width | माप | नक्शे की चौड़ाई। |
| height | माप | नक्शे की ऊँचाई। |
| renderer | रेंडरर | उपयोग करने के लिए रेंडरर। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कोई भी तर्क `null`। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../../aspose.gis/gisexception/) | GIS डेटा को प्रोसेस या पढ़ते समय एक त्रुटि हुई। |
| ArgumentException | चौड़ाई या ऊँचाई की इकाई है !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | चौड़ाई या ऊँचाई नकारात्मक या शून्य है। |

### साथ ही देखें

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(string, Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage_2}

इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है।

```csharp
public void AsImage(string outputPath, Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| outputPath | String | आउटपुट छवि का पथ। |
| width | माप | नक्शे की चौड़ाई। |
| height | माप | नक्शे की ऊँचाई। |
| renderer | रेंडरर | उपयोग करने के लिए रेंडरर। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कोई भी तर्क `null`। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../../aspose.gis/gisexception/) | GIS डेटा को प्रोसेस या पढ़ते समय एक त्रुटि हुई। |
| ArgumentException | चौड़ाई या ऊँचाई की इकाई है !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | चौड़ाई या ऊँचाई नकारात्मक या शून्य है। |

### साथ ही देखें

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsImage(Measurement, Measurement, Renderer, VectorSymbolizer) {#asimage}

इस ज्यामिति को छवि प्रतिनिधित्व में निर्यात करता है।

```csharp
public Stream AsImage(Measurement width, Measurement height, Renderer renderer, 
    VectorSymbolizer symbolizer = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| width | माप | नक्शे की चौड़ाई। |
| height | माप | नक्शे की ऊँचाई। |
| renderer | रेंडरर | उपयोग करने के लिए रेंडरर। |
| सिंबोलाइज़र | VectorSymbolizer | रेंडरिंग के लिए उपयोग करने वाला सिंबोलाइज़र। यदि `null` है, तो डिफ़ॉल्ट सिंबोलाइज़र उपयोग किया जाता है। |

### रिटर्न वैल्यू

छवि को स्ट्रीम के रूप में

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | कोई भी तर्क `null`। |
| IOException | एक I/O त्रुटि हुई। |
| [GisException](../../../aspose.gis/gisexception/) | GIS डेटा को प्रोसेस या पढ़ते समय एक त्रुटि हुई। |
| ArgumentException | चौड़ाई या ऊँचाई की इकाई है !:SpatialReferencing.Unit.MapUnits. |
| ArgumentOutOfRangeException | चौड़ाई या ऊँचाई नकारात्मक या शून्य है। |

### साथ ही देखें

* struct [Measurement](../../../aspose.gis.rendering/measurement/)
* class [Renderer](../../../aspose.gis.rendering/renderer/)
* class [VectorSymbolizer](../../../aspose.gis.rendering.symbolizers/vectorsymbolizer/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


