---
title: "IMultiSurface.ToLinearGeometry"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IMultiSurface मेथड। डिफ़ॉल्ट टॉलरेंस का उपयोग करके इस geometry का लगभग या समतुल्य नॉन-कर्व संस्करण प्राप्त करता है"
type: docs
weight: 20
url: /hi/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

डिफ़ॉल्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IMultiPolygon ToLinearGeometry()
```

### रिटर्न वैल्यू

एक [`IMultiPolygon`](../../imultipolygon/) जो इस [`IMultiSurface`](../) के बराबर या उसके समान है। यह `ToLinearGeometry` का डिफ़ॉल्ट `tolerance` के साथ समतुल्य है। डिफ़ॉल्ट `tolerance` का मान इस geometry के [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) पर निर्भर करता है:  प्रोजेक्टेड SRS के लिए टॉलरेंस 0.001 मीटर (SRS इकाइयों में)  जियोग्राफिक SRS के लिए टॉलरेंस `1e-5` डिग्री (SRS इकाइयों में)  अज्ञात SRS के लिए टॉलरेंस `1e-5`  लागू किए गए ट्रांसफ़ॉर्मेशन के बारे में अधिक विवरण के लिए `ToLinearGeometry` विनिर्देश देखें।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

निर्दिष्ट `tolerance` का उपयोग करके इस ज्यामिति का अनुमानित या समतुल्य गैर-वक्र संस्करण प्राप्त करता है।

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| टॉलरेंस | Double | `tolerance` उपयोग करने के लिए। परिणाम यह सुनिश्चित किया गया है कि यह वक्र ज्योमेट्री से `tolerance` से कम दूरी पर हो, जब तक कि ज्योमेट्री को रैखिक बनाने के लिए आवश्यक बिंदुओं की संख्या प्रति-चतुर्थांश अधिकतम, जो वर्तमान में 10000 बिंदु है, से अधिक न हो। |

### रिटर्न वैल्यू

एक [`IMultiPolygon`](../../imultipolygon/) जो इस [`IMultiSurface`](../) के समान या समतुल्य है: यदि यह वस्तु स्वयं [`IMultiPolygon`](../../imultipolygon/) है तो परिणाम इस वस्तु के समान है। यदि यह वस्तु [`IMultiPolygon`](../../imultipolygon/) नहीं है - सभी सतहें रैखिक की जाती हैं और नया `IMultiPolygon` बनाया जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` `0` से कम या बराबर है। |
| InvalidOperationException | यह ज्योमेट्री इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं हो सकता। |

### साथ ही देखें

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)


