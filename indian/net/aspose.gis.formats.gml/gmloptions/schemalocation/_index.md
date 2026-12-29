---
title: "GmlOptions.SchemaLocation"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "GmlOptions प्रॉपर्टी। स्पेस से अलग किए गए URI जोड़े की सूची। प्रत्येक जोड़े में पहला URI नेमस्पेस का URI है और दूसरा URI नेमस्पेस के XML स्कीमा का पाथ है। यदि इसे null पर सेट किया जाता है तो GmlDriver दस्तावेज़ के रूट एलिमेंट से schemaLocation पढ़ने का प्रयास करेगा। डिफ़ॉल्ट मान null है।"
type: docs
weight: 50
url: /hi/net/aspose.gis.formats.gml/gmloptions/schemalocation/
---
## GmlOptions.SchemaLocation property

स्पेस से अलग किए गए URI जोड़े की सूची। प्रत्येक जोड़े में पहला URI नेमस्पेस का URI है, दूसरा URI नेमस्पेस के XML स्कीमा का पाथ है। यदि इसे `null` पर सेट किया जाता है, तो [`GmlDriver`](../../gmldriver/) रूट एलिमेंट से schemaLocation पढ़ने का प्रयास करेगा। डिफ़ॉल्ट मान `null` है।

```csharp
public string SchemaLocation { get; set; }
```

## टिप्पणियाँ

Aspose.GIS GML फ़ाइल के XML स्कीमा का उपयोग करके [`FeatureAttributeCollection`](../../../aspose.gis/featureattributecollection/) बनाता है। डिफ़ॉल्ट रूप से, स्कीमा लोकेशन schemaLocation एट्रिब्यूट से निकाली जाती है। यदि ऐसा एट्रिब्यूट नहीं है या वह अमान्य स्थान की ओर इशारा करता है, तो Aspose.GIS GML फ़ाइल को पढ़ने में विफल रहेगा। इस स्थिति में - इस विकल्प को सेट करें, ताकि Aspose.GIS स्कीमा लोड कर सके।

## उदाहरण

"http://site.com/namespace http://site.com/schema.xsd"

### साथ ही देखें

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)


