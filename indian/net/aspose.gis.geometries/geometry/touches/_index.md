---
title: "Geometry.Touches"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। निर्धारित करती है कि यह ज्यामिति और निर्दिष्ट ज्यामिति स्पर्श करती हैं या नहीं"
type: docs
weight: 430
url: /hi/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति स्पर्श करते हैं या नहीं।

```csharp
public bool Touches(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति किसी अन्य ज्यामिति को "स्पैशली टचेज़" करती है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में जाँचती है कि ज्यामितियाँ एक-दूसरे को स्पर्श करती हैं या नहीं। दो ज्यामितियाँ तब एक-दूसरे को स्पर्श करती हैं जब उनके पास कम से कम एक सीमा बिंदु समान हो, लेकिन कोई भी आंतरिक बिंदु न हो। अर्थात: दो [`LineString`](../../linestring/) एक-दूसरे को स्पर्श करती हैं यदि वे एक अंत बिंदु साझा करती हैं, लेकिन कोई खंड साझा नहीं करतीं, दो बहुभुज एक-दूसरे को स्पर्श करते हैं यदि वे बाहरी या आंतरिक रिंग का हिस्सा साझा करते हैं, लेकिन उनके आंतरिक भाग ओवरलैप नहीं होते। यह विधि इसके बराबर है:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

DE-9IM और "spatially touches" संबंध के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


