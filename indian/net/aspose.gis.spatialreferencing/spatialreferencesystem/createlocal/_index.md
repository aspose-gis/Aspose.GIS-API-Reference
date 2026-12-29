---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। स्थानीय Spatial Reference System बनाएं"
type: docs
weight: 370
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

स्थानीय स्थानिक संदर्भ प्रणाली बनाएं।

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | Spatial Reference System का नाम। |
| डेटम | LocalDatum | SRS में उपयोग किया जाने वाला डेटम। |
| इकाई | इकाई | SRS में उपयोग की जाने वाली इकाई। |
| अक्ष | ICollection`1 | SRS में उपयोग किए जाने वाले Axises। खाली नहीं होना चाहिए। |
| पहचानकर्ता | पहचानकर्ता | पहचानकर्ता, जिसे SRS से जोड़ा जाएगा। पहचानकर्ता को जोड़ने से अन्य SRS पैरामीटर नहीं बदलेंगे। यह आपके ऊपर है कि पहचानकर्ता और SRS पैरामीटर की संगतता सुनिश्चित करें। |

### रिटर्न वैल्यू

नया स्थानीय Spatial Reference System।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | कम से कम एक axis होना चाहिए। |
| InvalidOperationException | *axises* खाली है। |
| ArgumentNullException | कोई भी तर्क, *identifier* को छोड़कर, null है। |

### साथ ही देखें

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


