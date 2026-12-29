---
title: "GeographicDatum.GeographicDatum"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GeographicDatum कंस्ट्रक्टर। नया इंस्टेंस बनाता है"
type: docs
weight: 10
url: /hi/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

नया इंस्टेंस बनाता है।

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | इस डेटम का नाम। |
| एलिप्सॉइड | Ellipsoid | इस डेटम का एलिप्सॉइड। null नहीं हो सकता। |
| toWgs84Parameters | BursaWolfParameters | बुर्सा वुल्फ फ़ॉर्मूले को दिए जा सकने वाले पैरामीटर, जो इस डेटम में निर्देशांक को WGS84 डेटम में बदलने के लिए हैं। यदि यह डेटम WGS84 के करीब है और कोई रूपांतरण आवश्यक नहीं है, तो सभी मान 0 सेट किए हुए बुर्सा वुल्फ पैरामीटर पास करें। यदि null है, तो ToWgs84 को [`IsNull`](../../bursawolfparameters/isnull/) पैरामीटर पर सेट किया जाएगा। |
| पहचानकर्ता | पहचानकर्ता | इस डेटम का पहचानकर्ता। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | एलिप्सॉइड null है। |

### साथ ही देखें

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)


