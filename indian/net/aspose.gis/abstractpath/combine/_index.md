---
title: "AbstractPath.Combine"
second_title: "Aspose.GIS for .NET API रेफ़रेंस"
description: "AbstractPath मेथड। इस AbstractPath को निर्दिष्ट पाथ कॉम्पोनेन्ट्स के साथ मिलाता है।"
type: docs
weight: 50
url: /hi/net/aspose.gis/abstractpath/combine/
---
## AbstractPath.Combine method

इस [`AbstractPath`](../) को निर्दिष्ट पाथ कॉम्पोनेन्ट्स के साथ मिलाता है।

```csharp
public virtual AbstractPath Combine(string location)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| location | String | इस [`AbstractPath`](../) में जोड़ने के लिए एक पाथ कॉम्पोनेन्ट। |

### रिटर्न वैल्यू

एक नया [`AbstractPath`](../) जो एक [`Location`](../location/) की ओर इशारा करता है, जो इस [`AbstractPath`](../) और आर्ग्यूमेंट के लोकेशन्स के संयोजन से बनता है।

## टिप्पणियाँ

आमतौर पर इस मेथड को एक इनहेरिटर द्वारा ओवरराइड नहीं किया जाना चाहिए। डिफ़ॉल्ट इम्प्लीमेंटेशन इस [`Location`](../location/) को आर्ग्यूमेंट के साथ जोड़ता है और संयोजित स्ट्रिंग को आर्ग्यूमेंट के रूप में लेकर [`WithLocation`](../withlocation/) मेथड को कॉल करता है। संयोजन परिणाम निम्न प्रकार परिभाषित है: यदि आर्ग्यूमेंट [`Separator`](../separator/) से शुरू होता है, तो संयोजन परिणाम आर्ग्यूमेंट के बराबर होता है; अन्यथा, यदि [`Location`](../location/) [`Separator`](../separator/) पर समाप्त होता है, तो संयोजन परिणाम ` + ` के बराबर होता है; अन्यथा, परिणाम ` + + ` के बराबर होता है।

### साथ ही देखें

* class [AbstractPath](../)
* namespace [Aspose.Gis](../../abstractpath/)
* assembly [Aspose.GIS](../../../)


