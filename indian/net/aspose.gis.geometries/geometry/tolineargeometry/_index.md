---
title: "Geometry.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry method. इस ज्यामिति का अनुमानित या समकक्ष गैर-वक्र संस्करण डिफ़ॉल्ट tolerance का उपयोग करके प्राप्त करता है"
type: docs
weight: 400
url: /hi/net/aspose.gis.geometries/geometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometry ToLinearGeometry()
```

### रिटर्न वैल्यू

एक ज्यामिति जिसमें कोई वक्र ज्यामिति नहीं है। यह डिफ़ॉल्ट `tolerance` के साथ [`ToLinearGeometry`](../../igeometry/tolineargeometry/) के समकक्ष है। डिफ़ॉल्ट `tolerance` इस ज्यामिति के [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) द्वारा परिभाषित है:  प्रोजेक्टेड SRS के लिए Tolerance 0.001 मीटर (SRS इकाइयों में)  जियोग्राफिक SRS के लिए Tolerance `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए Tolerance `1e-5` अधिक विवरण के लिए कि कौन-से रूपांतरण लागू होते हैं, देखें [`ToLinearGeometry`](../../igeometry/tolineargeometry/) विनिर्देशन।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्यामिति से `tolerance` से कम दूरी पर हो, जब तक कि ज्यामिति को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक ज्यामिति, जिसमें कोई वक्र ज्यामिति नहीं है। निम्नलिखित रूपांतरण लागू किए जाते हैं: CircularStrings को रैखिक किया जाता है (निर्दिष्ट *tolerance* के साथ LineStrings में परिवर्तित किया जाता है) CompoundCurves को `LineString`s में जोड़ा जाता है CurvePolygons को Polygons में परिवर्तित किया जाता है MultiCurves को MultiLineStrings में परिवर्तित किया जाता है MultiSurfaces को MultiPolygons में परिवर्तित किया जाता है  परिणामस्वरूप, आउटपुट ज्यामिति का [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) `false` है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


