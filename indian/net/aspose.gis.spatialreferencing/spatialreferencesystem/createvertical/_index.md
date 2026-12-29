---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। वर्टिकल SRS बनाएं"
type: docs
weight: 390
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

वर्टिकल SRS बनाएं।

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | SRS का नाम। यदि `null`। |
| verticalDatum | VerticalDatum | SRS में उपयोग किया जाने वाला डेटम। |
| verticalUnit | Unit | SRS में उपयोग किया जाने वाला इकाई। यदि `null` है, तो [`Meter`](../../unit/meter/) उपयोग किया जाएगा। |
| verticalAxis | अक्ष | SRS में उपयोग किया जाने वाला अक्ष \"up\" या \"down\" दिशा के साथ। यदि `null` है, तो ऊपर दिशा वाला अक्ष उपयोग किया जाएगा। |
| पहचानकर्ता | पहचानकर्ता | पहचानकर्ता, जिसे SRS से जोड़ा जाएगा। पहचानकर्ता को जोड़ने से अन्य SRS पैरामीटर नहीं बदलेंगे। यह आपके ऊपर है कि पहचानकर्ता और SRS पैरामीटर की संगतता सुनिश्चित करें। |

### रिटर्न वैल्यू

नया वर्टिकल SRS।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | *verticalAxis* दिशा ऊपर या नीचे नहीं है। |
| ArgumentNullException | कुछ आवश्यक पैरामीटर null हैं। |

### साथ ही देखें

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


