---
title: "IGeometry.Difference"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि। इस ज्यामिति से निर्दिष्ट ज्यामिति को घटाता है"
type: docs
weight: 170
url: /hi/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

इस ज्यामिति से निर्दिष्ट ज्यामिति को घटाता है।

```csharp
public IGeometry Difference(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | घटाने के लिए एक ज्योमेट्री। |

### रिटर्न वैल्यू

एक ज्योमेट्री जो इस ज्योमेट्री और एक आर्ग्यूमेंट के अंतर को दर्शाती है। परिणामस्वरूप ज्योमेट्री में बिंदुओं का सेट होता है जो इस ज्योमेट्री में मौजूद है लेकिन आर्ग्यूमेंट में नहीं है।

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


