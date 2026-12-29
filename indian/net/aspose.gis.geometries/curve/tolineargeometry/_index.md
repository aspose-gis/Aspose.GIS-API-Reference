---
title: "Curve.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Curve मेथड। डिफ़ॉल्ट सहनशीलता का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर‑वक्र संस्करण प्राप्त करता है"
type: docs
weight: 70
url: /hi/net/aspose.gis.geometries/curve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public ILineString ToLinearGeometry()
```

### रिटर्न वैल्यू

एक [`ILineString`](../../ilinestring/) जो इस वक्र के समान या उसके बराबर है। यह डिफ़ॉल्ट `tolerance` के साथ [`ToLinearGeometry`](../../icurve/tolineargeometry/) के बराबर है। डिफ़ॉल्ट `tolerance` का मान इस ज्यामिति के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है:  प्रोजेक्टेड SRS के लिए सहनशीलता 0.001 मीटर (SRS इकाइयों में)  भौगोलिक SRS के लिए सहनशीलता `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए सहनशीलता `1e-5` अधिक विवरण के लिए कि कौन‑से परिवर्तन लागू होते हैं, देखें [`ToLinearGeometry`](../../icurve/tolineargeometry/) विनिर्देश।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्योमेट्री से `tolerance` से कम दूरी पर हो, जब तक कि ज्योमेट्री को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम, जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक [`ILineString`](../../ilinestring/) जो इस वक्र के समान या उसके बराबर है:  यदि यह वस्तु स्वयं [`ILineString`](../../ilinestring/) है तो परिणाम इस वस्तु के बराबर है। यदि यह वस्तु [`ICircularString`](../../icircularstring/) है तो परिणाम निर्दिष्ट *tolerance* के साथ रैखिक किया गया वृत्तीय स्ट्रिंग होगा। यदि यह वस्तु [`ICompoundCurve`](../../icompoundcurve/) है - उससे सभी वक्र रैखिक किए जाते हैं और फिर उन्हें [`ILineString`](../../ilinestring/) में जोड़ा जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [ILineString](../../ilinestring/)
* class [Curve](../)
* namespace [Aspose.Gis.Geometries](../../curve/)
* assembly [Aspose.GIS](../../../)


