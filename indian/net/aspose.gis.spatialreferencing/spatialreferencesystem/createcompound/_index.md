---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। संयुक्त SRS बनाएं"
type: docs
weight: 340
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

संयुक्त SRS बनाएं।

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नाम | String | नए SRS का नाम। |
| हेड | SpatialReferenceSystem | नए SRS का हेड SRS। |
| टेल | SpatialReferenceSystem | नए SRS का टेल SRS। |
| पहचानकर्ता | पहचानकर्ता | पहचानकर्ता, जिसे SRS से जोड़ा जाएगा। पहचानकर्ता को जोड़ने से अन्य SRS पैरामीटर नहीं बदलेंगे। यह आपके ऊपर है कि पहचानकर्ता और SRS पैरामीटर की संगतता सुनिश्चित करें। |

### रिटर्न वैल्यू

नया संयुक्त Compound SRS।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | *identifier* को छोड़कर कोई भी तर्क `null` है। |
| InvalidOperationException | *head* या *tail* स्वयं सम्मिलित SRS हैं। |

### साथ ही देखें

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


