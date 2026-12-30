---
title: "सिंपलमार्कर क्लास"
type: docs
weight: 130
url: /hi/python-net/aspose.gis.rendering.symbolizers/simplemarker/
---

**Summary:** Simple point symbolizer.

**Module:** [aspose.gis.rendering.symbolizers](/psd/python-net/aspose.gis.rendering.symbolizers/)

**Full Name:** aspose.gis.rendering.symbolizers.SimpleMarker

**Inheritance:** VectorSymbolizer

**Aspose.PSD Version:** 25.9.0

## **Constructors**
| **Name** | **विवरण** |
| :- | :- |
| [SimpleMarker()](#SimpleMarker__1) | नए इंस्टेंस को इनिशियलाइज़ करता है [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker/) क्लास का। |
| [SimpleMarker(other)](#SimpleMarker_other_2) | नए इंस्टेंस को इनिशियलाइज़ करता है [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker/) क्लास का। |
## **Properties**
| **Name** | **Type** | **Access** | **विवरण** |
| :- | :- | :- | :- |
| fill_color | System.Drawing.Color | r/w | भरण के लिए रंग और पारदर्शिता निर्दिष्ट करता है। |
| horizontal_anchor_point | [HorizontalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/horizontalanchor) | r/w | निर्दिष्ट करता है कि मार्कर आकार का कौन सा पक्ष बिंदु स्थान के साथ क्षैतिज रूप से संरेखित होगा। |
| horizontal_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | बिंदु स्थान से आकार एंकर बिंदु तक क्षैतिज ऑफसेट निर्दिष्ट करता है। |
| null [static] | [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer) | r | यह [NullVectorSymbolizer](/psd/python-net/aspose.gis.rendering.symbolizers/nullvectorsymbolizer/) कुछ नहीं बनाता और प्रभावी रूप से उस ज्योमेट्री की रेंडरिंग को स्किप करता है जिस पर यह लागू किया गया है। |
| रोटेशन | double | r/w | प्रतीक के केंद्र बिंदु के बारे में उसकी घूर्णन को दशमलव डिग्री में निर्दिष्ट करता है।<br/>            सकारात्मक मान घड़ी की दिशा में घूर्णन दर्शाते हैं, नकारात्मक मान विपरीत दिशा में घूर्णन दर्शाते हैं। |
| shape_type | [MarkerShapeType](/psd/python-net/aspose.gis.rendering.symbolizers/markershapetype) | r/w | मार्कर का आकार निर्दिष्ट करता है। |
| size | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | मार्कर का आकार निर्दिष्ट करता है। |
| stroke_color | System.Drawing.Color | r/w | रेखा को दिया गया रंग और पारदर्शिता निर्दिष्ट करता है। |
| stroke_dash_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | रेखा की शुरुआत से डैश पैटर्न की शुरुआत तक की दूरी निर्दिष्ट करता है। |
| stroke_dash_pattern | System.Collections.Generic.IEnumerable<Measurement> | r/w | एक एरे ऑफ़ दूरी निर्दिष्ट करता है जो वैकल्पिक डैश और स्पेस की लंबाई को निर्धारित करता है<br/>            डैश्ड लाइनों में। |
| stroke_line_join | [LineJoin](/psd/python-net/aspose.gis.rendering/linejoin) | r/w | निर्धारित करता है कि रेखा खंडों के छेद पर रेखाएँ कैसे रेंडर की जाती हैं। |
| stroke_style | [StrokeStyle](/psd/python-net/aspose.gis.rendering/strokestyle) | r/w | सिंबल रेखाओं को कैसे खींचा जाना चाहिए, यह निर्दिष्ट करता है। |
| stroke_width | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | रेखा की चौड़ाई निर्दिष्ट करता है। |
| vertical_anchor_point | [VerticalAnchor](/psd/python-net/aspose.gis.rendering.symbolizers/verticalanchor) | r/w | निर्दिष्ट करता है कि मार्कर आकार का कौन सा पक्ष बिंदु स्थान के साथ लंबवत रूप से संरेखित होगा। |
| vertical_offset | [Measurement](/psd/python-net/aspose.gis.rendering/measurement) | r/w | बिंदु स्थान से आकार एंकर बिंदु तक लंबवत ऑफसेट निर्दिष्ट करता है। |
## **Methods**
| **Name** | **विवरण** |
| :- | :- |
| [clone()](#clone__1) | इस उदाहरण की प्रतिलिपि बनाता है। |


### Constructor: SimpleMarker() {#SimpleMarker__1}


```
 SimpleMarker() 
```

नए इंस्टेंस को इनिशियलाइज़ करता है [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker/) क्लास का।

### Constructor: SimpleMarker(other) {#SimpleMarker_other_2}


```
 SimpleMarker(other) 
```

नए इंस्टेंस को इनिशियलाइज़ करता है [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker/) क्लास का।

**Parameters:**

| पैरामीटर | प्रकार | विवरण |
| :- | :- | :- |
| other | [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker) | डेटा कॉपी करने के लिए दूसरा [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker/)। |

### Method: clone() {#clone__1}


```
 clone() 
```

इस उदाहरण की प्रतिलिपि बनाता है।

**Returns**

| प्रकार | विवरण |
| :- | :- |
| [SimpleMarker](/psd/python-net/aspose.gis.rendering.symbolizers/simplemarker) | इस इंस्टेंस की एक क्लोन। |


