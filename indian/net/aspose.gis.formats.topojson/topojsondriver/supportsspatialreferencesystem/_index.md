---
title: "TopoJsonDriver.SupportsSpatialReferenceSystem"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "TopoJsonDriver मेथड। निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं"
type: docs
weight: 60
url: /hi/net/aspose.gis.formats.topojson/topojsondriver/supportsspatialreferencesystem/
---
## TopoJsonDriver.SupportsSpatialReferenceSystem method

निर्धारित करता है कि निर्दिष्ट स्पैशियल रेफ़रेंस सिस्टम ड्राइवर द्वारा समर्थित है या नहीं।

```csharp
public override bool SupportsSpatialReferenceSystem(SpatialReferenceSystem spatialReferenceSystem)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| spatialReferenceSystem | SpatialReferenceSystem | स्थानिक संदर्भ प्रणाली। |

### रिटर्न वैल्यू

बूलियन मान, जो दर्शाता है कि निर्दिष्ट स्थानिक संदर्भ प्रणाली ड्राइवर द्वारा समर्थित है या नहीं।

## टिप्पणियाँ

TopoJSON के लिए, एकमात्र समर्थित स्पैशियल रेफ़रेंस सिस्टम 'null' है, क्योंकि TopoJSON फ़ाइल में स्पैशियल रेफ़रेंस सिस्टम की जानकारी संग्रहीत करने का कोई तरीका नहीं है और TopoJSON स्पेसिफिकेशन यह निर्दिष्ट नहीं करता कि TopoJSON फ़ाइल में ज्यामितियों का स्पैशियल रेफ़रेंस सिस्टम क्या है।

### साथ ही देखें

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [TopoJsonDriver](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsondriver/)
* assembly [Aspose.GIS](../../../)


