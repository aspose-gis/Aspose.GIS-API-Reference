---
title: "FileDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "FileDriver मेथड। निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफरेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं"
type: docs
weight: 100
url: /hi/net/aspose.gis/filedriver/supportsspatialreferencesystem/
---
## FileDriver.SupportsSpatialReferenceSystem method

निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं।

```csharp
public abstract bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

बूलियन मान, जो दर्शाता है कि निर्दिष्ट स्पैशियल रेफरेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं। `null` को किसी भी ड्राइवर द्वारा समर्थित माना जाता है।

## टिप्पणियाँ

यदि स्पैशियल रेफरेंस सिस्टम समर्थित नहीं है, और आप इसे [`CreateLayer`](../createlayer/) मेथड को पास करते हैं, तो NotSupportedException फेंका जाएगा।

### साथ ही देखें

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [FileDriver](../)
* namespace [Aspose.Gis](../../filedriver/)
* assembly [Aspose.GIS](../../../)


