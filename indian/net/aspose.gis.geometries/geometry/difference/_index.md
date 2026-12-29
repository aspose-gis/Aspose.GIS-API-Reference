---
title: "Geometry.Difference"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। इस ज्योमेट्री से निर्दिष्ट ज्योमेट्री घटाता है"
type: docs
weight: 180
url: /hi/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


