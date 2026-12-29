---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometryCollection मेथड। डिफ़ॉल्ट tolerance का उपयोग करके इस ज्यामिति का अनुमानित या समान गैर‑वक्र संस्करण प्राप्त करता है।"
type: docs
weight: 60
url: /hi/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometryCollection ToLinearGeometry()
```

### रिटर्न वैल्यू

एक ज्यामिति, जिसमें कोई वक्र ज्यामितियाँ नहीं हैं। यह डिफ़ॉल्ट `tolerance` के साथ `ToLinearGeometry` के बराबर है। डिफ़ॉल्ट `tolerance` का मान इस ज्यामिति के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है:  प्रोजेक्टेड SRS के लिए सहनशीलता 0.001 मीटर (SRS इकाइयों में)  भौगोलिक SRS के लिए सहनशीलता `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए सहनशीलता `1e-5` अधिक विवरण के लिए कि कौन‑से परिवर्तन लागू होते हैं, देखें `ToLinearGeometry` विनिर्देश।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्योमेट्री से `tolerance` से कम दूरी पर हो, जब तक कि ज्योमेट्री को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम, जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक ज्यामिति, जिसमें कोई कर्व ज्यामिति नहीं है। निम्नलिखित परिवर्तन लागू किए जाते हैं: CircularStrings को रैखिक किया जाता है (निर्दिष्ट *tolerance* के साथ LineStrings में परिवर्तित किया जाता है) CompoundCurves को `LineString`s में जोड़ा जाता है CurvePolygons को Polygons में परिवर्तित किया जाता है MultiCurves को MultiCurves में परिवर्तित किया जाता है MultiSurfaces को MultiPolygons में परिवर्तित किया जाता है  परिणामस्वरूप, आउटपुट ज्यामिति का [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) `false` है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)


