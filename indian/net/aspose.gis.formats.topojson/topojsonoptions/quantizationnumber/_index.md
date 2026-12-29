---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "TopoJsonOptions प्रॉपर्टी। आउटपुट TopoJSON में निर्देशांक को क्वांटाइज़ करने और आर्क्स को डेल्टा-एन्कोड करने के लिए उपयोग किए जाने वाले क्वांटाइज़ेशन नंबर को निर्दिष्ट करती है।"
type: docs
weight: 50
url: /hi/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

आउटपुट TopoJSON में निर्देशांक को क्वांटाइज़ करने और आर्क्स को डेल्टा-एन्कोड करने के लिए उपयोग किए जाने वाले क्वांटाइज़ेशन संख्या को निर्दिष्ट करता है।

```csharp
public int? QuantizationNumber { get; set; }
```

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| ArgumentOutOfRangeException | आर्ग्युमेंट दो से कम है। |

## टिप्पणियाँ

यह लिखने का विकल्प है - यह पढ़ने को प्रभावित नहीं करता। यह विकल्प [`Transform`](../transform/) के साथ परस्पर अनन्य है - इन दो विकल्पों में से केवल एक `null` नहीं हो सकता। यदि यह `null` नहीं है - आउटपुट TopoJSON निर्देशांक निर्दिष्ट क्वांटाइज़ेशन नंबर के साथ क्वांटाइज़ किए जाते हैं और आर्क्स डेल्टा-एन्कोड होते हैं। क्वांटाइज़ेशन नंबर परिणामस्वरूप क्वांटाइज़्ड निर्देशांक में प्रत्येक आयाम के लिए अभिव्यक्त योग्य मानों की अधिकतम संख्या निर्धारित करता है; सामान्यतः दस की शक्ति चुनी जाती है। डिफ़ॉल्ट `null` है।

### साथ ही देखें

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)


