---
title: "IGeometry.GetDistanceTo"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "IGeometry विधि। इस ज्यामिति और निर्दिष्ट ज्यामिति के बीच न्यूनतम दूरी की गणना करता है"
type: docs
weight: 230
url: /hi/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) ज्यामितियों के समान नहीं हैं। आप समान स्थानिक संदर्भ प्रणाली में ज्यामितियों को परिवर्तित करने के लिए [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) का उपयोग कर सकते हैं। |

### साथ ही देखें

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)


