---
title: "SpatialReferenceSystem.CreateFromWkt"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "SpatialReferenceSystem मेथड। WKT WellKnown Text स्ट्रिंग के आधार पर नया SpatialReferenceSystem बनाता है।"
type: docs
weight: 20
url: /hi/net/aspose.gis.spatialreferencing/spatialreferencesystem/createfromwkt/
---
## SpatialReferenceSystem.CreateFromWkt method

`SpatialReferenceSystem` को WKT (Well-Known Text) स्ट्रिंग के आधार पर नया बनाता है।

```csharp
public static SpatialReferenceSystem CreateFromWkt(string wkt)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| wkt | String | WKT स्ट्रिंग। |

### रिटर्न वैल्यू

नया `SpatialReferenceSystem`।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| FormatException | wkt मानों की पदानुक्रम, उनका क्रम या प्रकार, गलत है। |
| NotSupportedException | WKT रूट एलिमेंट समर्थित नहीं है (उदाहरण के लिए यह FITTED_CS है)। |

### साथ ही देखें

* method [TryCreateFromWkt](../trycreatefromwkt/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)


