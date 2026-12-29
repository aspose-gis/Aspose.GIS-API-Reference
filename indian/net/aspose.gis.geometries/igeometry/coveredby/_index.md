---
title: "IGeometry.CoveredBy"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि. निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति द्वारा कवर की गई है या नहीं"
type: docs
weight: 140
url: /hi/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति द्वारा कवर की गई है या नहीं।

```csharp
public bool CoveredBy(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति "स्थानिक रूप से कवर" है किसी अन्य ज्यामिति द्वारा। `false` अन्यथा.

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि परीक्षण करती है कि क्या एक ज्यामिति DE-9IM प्रतिच्छेद मैट्रिक्स के संदर्भ में दूसरी द्वारा कवर की गई है। यह विधि के बराबर है:

```csharp
other.Covers(this);
```

### साथ ही देखें

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


