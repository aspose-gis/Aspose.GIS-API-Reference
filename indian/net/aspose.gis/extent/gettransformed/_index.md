---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "Extent विधि। निर्दिष्ट SpatialReferenceSystem में नया विस्तार लौटाता है जो इस विस्तार को सम्मिलित करता है।"
type: docs
weight: 150
url: /hi/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

निर्दिष्ट [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) में नया विस्तार लौटाता है जो इस विस्तार को सम्मिलित करता है।

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | परिवर्तित करने के लिए [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)। |

### रिटर्न वैल्यू

इस विस्तार को निर्दिष्ट SRS में परिवर्तन का परिणाम।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentNullException | आर्ग्यूमेंट `null` है। |
| NotSupportedException | प्रदान किए गए SRS में परिवर्तन समर्थित नहीं है। |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | परिवर्तन विफल रहा। |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) इस विस्तार का `null` है। |

### साथ ही देखें

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)


