---
title: "Geometry.GetBuffer"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति के चारों ओर एक बफ़र क्षेत्र की गणना करती है"
type: docs
weight: 210
url: /hi/net/aspose.gis.geometries/geometry/getbuffer/
---
## Geometry.GetBuffer method

इस ज्यामिति के चारों ओर एक बफ़र क्षेत्र गणना करता है।

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| distance | Double | बफ़र क्षेत्र की चौड़ाई। |
| quadrantSegments | Int32 | 90 डिग्री के वक्रता को अनुमानित करने के लिए उपयोग किए जाने वाले खंडों की संख्या। यह संख्या जितनी बड़ी होगी, वक्रों का अनुमान उतना ही बेहतर होगा। डिफ़ॉल्ट 30 है। |

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति से निर्दिष्ट दूरी के भीतर सभी बिंदुओं को दर्शाती है। परिणाम का प्रकार या तो [`Null`](../null/), [`IPolygon`](../../ipolygon/) या [`IMultiPolygon`](../../imultipolygon/) हो सकता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यह ज्यामिति इस प्रकार अमान्य है कि ऑपरेशन पूरा नहीं किया जा सकता। |
| ArgumentOutOfRangeException | Quadrant segments 0 या उससे कम है। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


