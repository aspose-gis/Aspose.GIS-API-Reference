---
title: "Geometry.Covers"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry विधि। निर्धारित करती है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं"
type: docs
weight: 160
url: /hi/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं।

```csharp
public bool Covers(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | एक ज्योमेट्री। |

### रिटर्न वैल्यू

`true` यदि यह ज्यामिति किसी अन्य ज्यामिति को "स्पैशली कवर" करती है। `false` अन्यथा।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | ज्योमेट्री में से एक अवैध है इस प्रकार कि ऑपरेशन समाप्त नहीं हो सकता। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में यह परीक्षण करती है कि एक ज्यामिति दूसरी को कवर करती है या नहीं। एक ज्यामिति दूसरी को तब कवर करती है जब वह दूसरी ज्यामिति के प्रत्येक बिंदु को सम्मिलित करती है। यह विधि [`SpatiallyContains`](../../igeometry/spatiallycontains/) के समान है, लेकिन यह अधिक बार `true` लौटाती है, क्योंकि यह आंतरिक और सीमा बिंदुओं के बीच अंतर नहीं करती। इसलिए, यदि ज्यामिति A, ज्यामिति B की सीमा पर स्थित है, तो [`SpatiallyContains`](../../igeometry/spatiallycontains/) `false` लौटाता है, जबकि यह विधि `true` लौटाती है। यह विधि के बराबर है:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### साथ ही देखें

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


