---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeometryCollection मेथड। डिफ़ॉल्ट टॉलरेंस का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है"
type: docs
weight: 220
url: /hi/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometryCollection ToLinearGeometry()
```

### रिटर्न वैल्यू

एक ज्यामिति, जिसमें कोई कर्व ज्यामिति नहीं है। यह डिफ़ॉल्ट `tolerance` के साथ [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) के समतुल्य है। डिफ़ॉल्ट `tolerance` का मान इस ज्यामिति के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है:  प्रोजेक्टेड SRS के लिए टॉलरेंस 0.001 मीटर (SRS इकाइयों में)  जियोग्राफिक SRS के लिए टॉलरेंस `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए टॉलरेंस `1e-5`  लागू किए गए परिवर्तन के बारे में अधिक विवरण के लिए [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) विनिर्देशन देखें।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह गारंटी देता है कि यह वक्र ज्यामिति से `tolerance` से कम दूरी पर है। |

### रिटर्न वैल्यू

एक ज्यामिति, जिसमें कोई कर्व ज्यामिति नहीं है। निम्नलिखित परिवर्तन लागू किए जाते हैं: CircularStrings को रैखिक किया जाता है (निर्दिष्ट *tolerance* के साथ LineStrings में परिवर्तित किया जाता है) CompoundCurves को `LineString`s में जोड़ा जाता है CurvePolygons को Polygons में परिवर्तित किया जाता है MultiCurves को MultiCurves में परिवर्तित किया जाता है MultiSurfaces को MultiPolygons में परिवर्तित किया जाता है  परिणामस्वरूप, आउटपुट ज्यामिति का [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) `false` है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)


