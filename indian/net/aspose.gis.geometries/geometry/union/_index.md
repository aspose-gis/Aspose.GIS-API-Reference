---
title: "Geometry.Union"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। इस ज्यामिति और एक निर्दिष्ट ज्यामिति को मिलाता है"
type: docs
weight: 440
url: /hi/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

इस ज्यामिति और निर्दिष्ट ज्यामिति को मिलाता है।

```csharp
public IGeometry Union(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्यामिति जिससे मिलाना है। |

### रिटर्न वैल्यू

एक ज्यामिति जो इस ज्यामिति और एक तर्क का संघ दर्शाती है। परिणामस्वरूप ज्यामिति में बिंदु सेट होता है जो इस ज्यामिति या तर्क में मौजूद है।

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


