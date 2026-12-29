---
title: "Geometry.Intersection"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच इंटरसेक्शन बनाती है।"
type: docs
weight: 270
url: /hi/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच प्रतिच्छेदन बनाता है।

```csharp
public IGeometry Intersection(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्यामिति जिससे प्रतिच्छेदन की गणना की जा सके। |

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति और एक तर्क के प्रतिच्छेदन को दर्शाती है। परिणामस्वरूप ज्यामिति में उन बिंदुओं का सेट होता है जो इस ज्यामिति और तर्क दोनों में उपस्थित होते हैं।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | *other* `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


