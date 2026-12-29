---
title: "Geometry.Crosses"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति क्रॉस करती हैं या नहीं"
type: docs
weight: 170
url: /hi/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

निर्धारित करता है कि यह ज्यामिति और निर्दिष्ट ज्यामिति क्रॉस करती हैं या नहीं।

```csharp
public bool Crosses(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति किसी अन्य ज्यामिति को "स्थानिक रूप से क्रॉस" करती है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह मेथड परीक्षण करता है कि ज्यामितियां DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में क्रॉस हैं या नहीं। दो ज्यामितियां एक-दूसरे को क्रॉस करती हैं यदि उनके कुछ लेकिन सभी नहीं आंतरिक बिंदु सामान्य हों और इंटरसेक्शन का आयाम कम हो कम से कम एक ज्यामिति के आयाम से। अर्थात: दो [`LineString`](../../linestring/) क्रॉस करते हैं, यदि वे 'X' अक्षर बनाते हैं, एक LineString और एक [`Polygon`](../../polygon/) क्रॉस करते हैं यदि LineString एक Polygon के आंतरिक भाग से गुजरता है। DE-9IM और "स्थानिक रूप से क्रॉस" संबंध के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


