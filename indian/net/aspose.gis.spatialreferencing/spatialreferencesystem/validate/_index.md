---
title: "SpatialReferenceSystem.Validate"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। निर्धारित करता है कि यह SRS वैध है या नहीं।"
type: docs
weight: 240
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

निर्धारित करें कि यह SRS मान्य है या नहीं।

```csharp
public abstract bool Validate(out string errorMessage)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| errorMessage | String& | यदि मेथड `false` लौटाता है, तो यह अमान्यता का विवरण है। |

### रिटर्न वैल्यू

`true` यदि SRS वैध है, अन्यथा `false`।

## टिप्पणियाँ

वैध SRS में वैध एलिप्सॉइड होना चाहिए। - Geographic SRS में ठीक एक East/West अक्ष, ठीक एक North/South अक्ष, और वैकल्पिक Up/Down अक्ष होना चाहिए (वैकल्पिक अक्ष तब मौजूद होता है जब Geographic SRS 2D Geographic SRS और vertical SRS के संयोजन से बना हो)। - Projected SRS में ठीक एक East/West अक्ष, ठीक एक North/South अक्ष, और वैकल्पिक Up/Down अक्ष होना चाहिए (वैकल्पिक अक्ष तब मौजूद होता है जब Projected SRS 2D Geographic SRS और vertical SRS के संयोजन से बना हो)। - Geocentric SRS में ठीक एक East/West अक्ष, ठीक एक North/South अक्ष और ठीक एक Other अक्ष होना चाहिए। - Vertical SRS में ठीक एक Up/Down अक्ष होना चाहिए। - Local SRS में कम से कम एक अक्ष होना चाहिए। अक्षों की दिशाएँ मीटर नहीं हैं। - Compound SRS को वैध Geographic/Projected और वैध Vertical SRS के संयोजन के रूप में होना चाहिए।

### साथ ही देखें

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


