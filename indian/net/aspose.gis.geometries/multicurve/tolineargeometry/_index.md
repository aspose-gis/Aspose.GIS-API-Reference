---
title: "MultiCurve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "MultiCurve मेथड। निर्दिष्ट सहनशीलता का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर‑वक्र संस्करण प्राप्त करता है"
type: docs
weight: 70
url: /hi/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्योमेट्री से `tolerance` से कम दूरी पर हो, जब तक कि ज्योमेट्री को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम, जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक [`IMultiLineString`](../../imultilinestring/) जो इस [`IMultiCurve`](../../imulticurve/) के समान या समतुल्य है: यदि यह ऑब्जेक्ट स्वयं [`IMultiLineString`](../../imultilinestring/) है तो परिणाम इस ऑब्जेक्ट के समान है यदि यह ऑब्जेक्ट [`IMultiLineString`](../../imultilinestring/) नहीं है - सभी वक्रों को रैखिक किया जाता है और नया `IMultiLineString` बनाया जाता है

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IMultiLineString ToLinearGeometry()
```

### रिटर्न वैल्यू

एक [`IMultiLineString`](../../imultilinestring/) जो इस [`IMultiCurve`](../../imulticurve/) के समान या समतुल्य है। यह डिफ़ॉल्ट `tolerance` के साथ [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) का समतुल्य है। डिफ़ॉल्ट `tolerance` का मान इस ज्यामिति के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है: प्रोजेक्टेड SRS के लिए सहनशीलता 0.001 मीटर (SRS इकाइयों में) भू‑आकृतिक SRS के लिए सहनशीलता `1e-5` डिग्री (SRS इकाइयों में) अज्ञात SRS के लिए सहनशीलता `1e-5` अधिक विवरण के लिए कि कौन‑से रूपांतरण लागू होते हैं, देखें [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) विनिर्देशन।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)


