---
title: "IGeometry.Disjoint"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि। निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति से अलग है या नहीं"
type: docs
weight: 180
url: /hi/net/aspose.gis.geometries/igeometry/disjoint/
---
## IGeometry.Disjoint method

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति से अलग है या नहीं।

```csharp
public bool Disjoint(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति किसी अन्य ज्यामिति से "spatially disjoint" है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह मेथड परीक्षण करता है कि क्या ज्यामितियाँ DE-9IM प्रतिच्छेदन मैट्रिक्स के संदर्भ में अलग हैं। मूल रूप से, यह जांचता है कि दो ज्यामितियों में कोई सामान्य बिंदु नहीं है। यह मेथड समान है:

```csharp
this.Relate(other, "FF*FF****");
```

DE-9IM के बारे में अधिक विवरण के लिए OpenGIS Simple Features Specification देखें।

### साथ ही देखें

* method [Intersects](../intersects/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


