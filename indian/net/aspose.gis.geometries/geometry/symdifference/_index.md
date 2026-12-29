---
title: "Geometry.SymDifference"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति और एक निर्दिष्ट ज्यामिति के बीच सममित अंतर बनाता है"
type: docs
weight: 380
url: /hi/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच सममित अंतर बनाता है।

```csharp
public IGeometry SymDifference(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्यामिति जिसके साथ सममित अंतर की गणना की जाएगी। |

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति और एक तर्क के सममित अंतर को दर्शाती है। परिणामस्वरूप ज्यामिति में बिंदु सेट होता है जो एक ज्यामिति में मौजूद है लेकिन दोनों में नहीं।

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


