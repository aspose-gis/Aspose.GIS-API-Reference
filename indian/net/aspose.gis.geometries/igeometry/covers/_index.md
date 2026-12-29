---
title: "IGeometry.Covers"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry method. निर्धारित करता है कि यह ज्यामिति निर्दिष्ट ज्यामिति को कवर करती है या नहीं"
type: docs
weight: 150
url: /hi/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

## टिप्पणियाँ

यह विधि जांचती है कि क्या एक ज्यामिति DE-9IM इंटरसेक्शन मैट्रिक्स के संदर्भ में दूसरी ज्यामिति को कवर करती है। एक ज्यामिति दूसरी को कवर करती है, यदि वह दूसरी ज्यामिति के सभी बिंदुओं को सम्मिलित करती है। यह विधि [`SpatiallyContains`](../spatiallycontains/) के समान है, लेकिन यह `true` अधिक बार लौटाती है, क्योंकि यह आंतरिक और सीमा बिंदुओं के बीच अंतर नहीं करती। इसलिए, यदि ज्यामिति A, ज्यामिति B की सीमा पर स्थित है, तो [`SpatiallyContains`](../spatiallycontains/) `false` लौटाता है, जबकि यह विधि `true` लौटाती है। यह विधि के बराबर है:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### साथ ही देखें

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


