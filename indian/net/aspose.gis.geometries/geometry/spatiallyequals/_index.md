---
title: "Geometry.SpatiallyEquals"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति के समान स्थानिक रूप से है या नहीं"
type: docs
weight: 370
url: /hi/net/aspose.gis.geometries/geometry/spatiallyequals/
---
## Geometry.SpatiallyEquals method

निर्धारित करता है कि यह ज्यामिति स्थानिक रूप से निर्दिष्ट ज्यामिति के बराबर है या नहीं।

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति निर्दिष्ट ज्यामिति के "स्पैशली बराबर" है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में समानता का परीक्षण करती है। यह घटकों के क्रम (जैसे, बहुभुज में आंतरिक रिंग्स का क्रम), Z और M मानों पर निर्भर नहीं करती। मूलतः, यह परीक्षण करती है कि दो ज्यामितियाँ दो‑आयामी स्थान पर प्रोजेक्ट होने पर समान "स्पेस" घेरती हैं। यह विधि के बराबर है:

```csharp
this.Relate(other, "T*F**FFF*");
```

DE-9IM के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


