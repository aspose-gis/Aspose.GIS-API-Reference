---
title: "Surface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Surface मेथड. डिफ़ॉल्ट टॉलरेंस का उपयोग करके इस ज्योमेट्री का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है"
type: docs
weight: 40
url: /hi/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IPolygon ToLinearGeometry()
```

### रिटर्न वैल्यू

एक [`IPolygon`](../../ipolygon/) जो इस `ISurface` के बराबर या उसके समान है। यह डिफ़ॉल्ट `tolerance` के साथ [`ToLinearGeometry`](../../isurface/tolineargeometry/) का समतुल्य है। डिफ़ॉल्ट `tolerance` का मान इस ज्योमेट्री के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है:  प्रोजेक्टेड SRS के लिए टॉलरेंस 0.001 मीटर (SRS इकाइयों में)  जियोग्राफिक SRS के लिए टॉलरेंस `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए टॉलरेंस `1e-5`  लागू किए गए ट्रांसफ़ॉर्मेशन के बारे में अधिक विवरण के लिए [`ToLinearGeometry`](../../isurface/tolineargeometry/) विनिर्देश देखें।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्योमेट्री से `tolerance` से कम दूरी पर हो, जब तक कि ज्योमेट्री को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम, जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक [`IPolygon`](../../ipolygon/) जो इस `ISurface` के बराबर या उसके समान है:  यदि यह ऑब्जेक्ट स्वयं [`IPolygon`](../../ipolygon/) है तो परिणाम इस ऑब्जेक्ट के बराबर है। यदि यह ऑब्जेक्ट [`IPolygon`](../../ipolygon/) नहीं है तो इसे रैखिक किया जाता है और [`IPolygon`](../../ipolygon/) बनाया जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)


