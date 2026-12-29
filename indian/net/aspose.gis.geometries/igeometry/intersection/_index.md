---
title: "IGeometry.Intersection"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि। इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच एक प्रतिच्छेदन बनाता है"
type: docs
weight: 260
url: /hi/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


