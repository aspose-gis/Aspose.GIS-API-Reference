---
title: "Geometry.Overlaps"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। यह निर्धारित करता है कि यह ज्योमेट्री निर्दिष्ट ज्योमेट्री के साथ ओवरलैप करती है या नहीं"
type: docs
weight: 290
url: /hi/net/aspose.gis.geometries/geometry/overlaps/
---
## Geometry.Overlaps method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह मेथड परीक्षण करता है कि क्या ज्योमेट्री DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में ओवरलैप हैं। दो ज्योमेट्री ओवरलैप करती हैं यदि उनके कुछ लेकिन सभी आंतरिक बिंदु समान नहीं होते और ज्योमेट्री का इंटरसेक्शन स्वयं ज्योमेट्री के समान आयाम रखता है। दो पॉइंट ज्योमेट्री या दो सतह (Surface) ज्योमेट्री के लिए यह मेथड बराबर है:

```csharp
this.Relate(other, "T*T***T**");
```

दो लाइन ज्योमेट्री के लिए यह मेथड बराबर है:

```csharp
this.Relate(other, "1*T***T**");
```

दो ऐसी ज्योमेट्री जिनकी [`Dimension`](../../igeometry/dimension/) समान नहीं है, इस मेथड हमेशा `false` लौटाता है। DE-9IM और "spatially overlaps" संबंध के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


