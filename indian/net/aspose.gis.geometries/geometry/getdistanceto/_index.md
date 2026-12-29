---
title: "Geometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Geometry मेथड। इस ज्योमेट्री और निर्दिष्ट ज्योमेट्री के बीच न्यूनतम दूरी की गणना करता है।"
type: docs
weight: 240
url: /hi/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच न्यूनतम दूरी गणना करता है।

```csharp
public double GetDistanceTo(IGeometry other)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| अन्य | IGeometry | जिस ज्योमेट्री की दूरी खोजनी है, वह। |

### रिटर्न वैल्यू

यदि दोनों ज्योमेट्री [`IsEmpty`](../isempty/) नहीं हैं - तो ज्योमेट्री के निकटतम बिंदुओं के बीच दूरी। यदि कम से कम एक ज्योमेट्री खाली है तो -1 लौटाया जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) के ज्योमेट्री समान नहीं हैं। आप ज्योमेट्री को समान स्पैटियल रेफ़रेंस सिस्टम में बदलने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

### साथ ही देखें

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)


