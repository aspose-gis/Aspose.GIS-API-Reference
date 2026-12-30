---
title: "RasterImageMarker क्लास"
type: docs
weight: 80
url: /hi/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/
---

**Summary:** This symbolizer renders a provided raster image.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.RasterImageMarker

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [RasterImageMarker(image_path)](#RasterImageMarker_image_path_1) | नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का। |
| [RasterImageMarker(image_path)](#RasterImageMarker_image_path_2) | नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का। |
| [RasterImageMarker(other)](#RasterImageMarker_other_3) | नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| height | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | मार्कर की ऊँचाई निर्दिष्ट करता है। |
| horizontal_anchor_point | [HorizontalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/horizontalanchor) | r/w | निर्दिष्ट करता है कि मार्कर आकार का कौन सा पक्ष बिंदु स्थान के साथ क्षैतिज रूप से संरेखित होगा। |
| horizontal_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | बिंदु स्थान से आकार एंकर बिंदु तक क्षैतिज ऑफसेट निर्दिष्ट करता है। |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | यह [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/) कुछ नहीं बनाता और प्रभावी रूप से उस ज्योमेट्री की रेंडरिंग को स्किप करता है जिस पर यह लागू किया गया है। |
| अपारदर्शिता | double | r/w | लेयर की अपारदर्शिता। डिफ़ॉल्ट मान 1.0 है। |
| रोटेशन | double | r/w | प्रतीक के केंद्र बिंदु के बारे में उसकी घूर्णन को दशमलव डिग्री में निर्दिष्ट करता है।<br/>            सकारात्मक मान घड़ी की दिशा में घूर्णन दर्शाते हैं, नकारात्मक मान विपरीत दिशा में घूर्णन दर्शाते हैं। |
| vertical_anchor_point | [VerticalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/verticalanchor) | r/w | निर्दिष्ट करता है कि मार्कर आकार का कौन सा पक्ष बिंदु स्थान के साथ लंबवत रूप से संरेखित होगा। |
| vertical_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | बिंदु स्थान से आकार एंकर बिंदु तक लंबवत ऑफसेट निर्दिष्ट करता है। |
| width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | मार्कर की चौड़ाई निर्दिष्ट करता है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [clone()](#clone__1) | इस उदाहरण की प्रतिलिपि बनाता है। |


### Constructor: RasterImageMarker(image_path) {#RasterImageMarker_image_path_1}


```
 RasterImageMarker(image_path) 
```

नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| image_path | स्ट्रिंग | फ़ाइल का पथ। |

### Constructor: RasterImageMarker(image_path) {#RasterImageMarker_image_path_2}


```
 RasterImageMarker(image_path) 
```

नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| image_path | [AbstractPath](/psd/python-net/aspose.gis/abstractpath) | फ़ाइल का पथ। |

### Constructor: RasterImageMarker(other) {#RasterImageMarker_other_3}


```
 RasterImageMarker(other) 
```

नया उदाहरण प्रारंभ करता है [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| other | [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker) | डेटा कॉपी करने के लिए अन्य [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker/) |

### Method: clone() {#clone__1}


```
 clone() 
```

इस उदाहरण की प्रतिलिपि बनाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [RasterImageMarker](/psd/python-net/aspose.gis.rendering.symbolizers/rasterimagemarker) | इस इंस्टेंस की एक क्लोन। |


