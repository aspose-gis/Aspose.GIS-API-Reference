---
title: "IGeometry.Overlaps"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि. निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के साथ ओवरलैप करती है या नहीं"
type: docs
weight: 280
url: /hi/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के साथ ओवरलैप करती है या नहीं।

```csharp
public bool Overlaps(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्योमेट्री किसी अन्य ज्योमेट्री के साथ "spatially overlaps" है। अन्यथा `false`।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह मेथड परीक्षण करता है कि क्या ज्योमेट्री DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में ओवरलैप हैं। दो ज्योमेट्री ओवरलैप करती हैं यदि उनके कुछ लेकिन सभी आंतरिक बिंदु समान नहीं होते और ज्योमेट्री का इंटरसेक्शन स्वयं ज्योमेट्री के समान आयाम रखता है। दो पॉइंट ज्योमेट्री या दो सतह (Surface) ज्योमेट्री के लिए यह मेथड बराबर है:

```csharp
this.Relate(other, "T*T***T**");
```

दो लाइन ज्योमेट्री के लिए यह मेथड बराबर है:

```csharp
this.Relate(other, "1*T***T**");
```

जब दो ज्यामितियों की [`Dimension`](../dimension/) समान नहीं होती है, तो यह विधि हमेशा `false` लौटाती है। अधिक विवरण के लिए OpenGIS Simple Features Specification देखें, जिसमें DE-9IM और "spatially overlaps" संबंध के बारे में बताया गया है।

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


